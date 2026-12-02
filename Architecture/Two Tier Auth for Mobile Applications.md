# Two-Tier Token Auth with Play Integrity (Android)

A practical build guide for the auth design: a **device token** (no login,
required by public endpoints) plus a **user token** (layered on top for account
actions), with **Play Integrity** attestation checked on the token-minting
endpoints.

- **Device token** = identifies an install. JWT claim: `deviceId`. No user.
- **User token** = device + logged-in user. JWT claims: `deviceId` + `userId`.
- **Attestation** = proof the request came from your real app, checked by your
  backend against Google before it mints any token.

All tokens are backend-signed JWTs (ES256). Access token ~30 min; refresh token
rotating, ~30 days. `accessToken` is the JWT you send on every request;
`refreshToken` is an opaque random string (not a JWT) used only to get a new
`accessToken`.

---

## Step 1 — Get a challenge (anti-replay nonce)

### What a nonce is

A **nonce** ("number used once") is a random, single-use, short-lived value the
**backend generates** and hands to the app. The app must fold it into the
integrity token it produces (Step 2). When the app sends that token back, the
backend checks the nonce is one it issued, hasn't been used, and hasn't expired.

**Why:** without it, an attacker who captures one valid integrity token could
replay it forever. The nonce makes every attestation one-time and time-bound.

### How it's generated and stored

32 bytes of CSPRNG randomness, base64url-encoded. Store it in **Redis** with a
short TTL so it expires on its own — no table, no cleanup job.

```python
def create_challenge():
    nonce = base64url(os.urandom(32))                  # cryptographically random
    redis.set(f"nonce:{nonce}", "", ex=120, nx=True)   # 120s TTL, create-only
    return { "nonce": nonce, "ttlSeconds": 120 }
```

Consuming it later (during Step 2's backend verification) is one atomic op:
`GETDEL nonce:<value>`. If that returns nil, the nonce was never issued, already
used, or expired → reject the request.

**Request**
```http
GET /v1/attest/challenge HTTP/1.1
Host: api.yourapp.com
```

**Response**
```http
HTTP/1.1 200 OK
Content-Type: application/json

{ "nonce": "mZ3Qx8R2kL8fQ9wV0pN7aZ4bXc1dYe2fGh3iJk4lMn9fK", "ttlSeconds": 120 }
```

Reference — requesting an integrity verdict:
https://developer.android.com/google/play/integrity/overview#make-api

---

## Step 2 — Register the device (bootstrap, first launch only)

This is where the `deviceId`, the request payload, the integrity token, and the
HTTP call come together.

**2.1 — Generate a device ID.** First launch only: a random UUID (**not** a
hardware ID), stored in the Keystore and reused forever after.

```kotlin
val deviceId = securePrefs.getOrPut("deviceId") { UUID.randomUUID().toString() }
```

**2.2 — Build the request payload.** Hold the exact body string in a variable —
`payloadJson` — because 2.3 attests over its bytes and 2.4 sends it verbatim.

```kotlin
val payloadJson = """
  {
    "deviceId": "$deviceId",
    "app": { "version": "1.0.0", "platform": "android" }
  }
""".trimIndent()
```

**2.3 — Produce an integrity token for this payload.** Hash the nonce (Step 1)
together with the **raw bytes of `payloadJson`** — the UTF-8 bytes of the exact
body string you'll put on the wire — and pass that hash to Play Integrity.
Binding the token to these bytes means it can't be reused on any other request.

```kotlin
// one-time: val manager = IntegrityManagerFactory.createStandard(context)
val bodyBytes = payloadJson.toByteArray(Charsets.UTF_8)   // raw bytes of 2.2
val hash      = sha256(nonce.toByteArray() + bodyBytes)   // nonce + body
val integrityToken = integrityManager
    .requestIntegrityToken(
        StandardIntegrityTokenRequest.builder()
            .setRequestHash(hash.base64())
            .build()
    ).await().token()                                     // Google-signed, encrypted
```

**2.4 — Send the request.** Same 2.2 JSON as the body, integrity token in the
header.

```http
POST /v1/devices/register HTTP/1.1
Host: api.yourapp.com
Content-Type: application/json
X-Integrity-Token: <integrityToken from 2.3>

{
  "deviceId": "7f3a1c9e-24b8-4d6f-b0a1-9c6a1f2e3d4c",
  "app": { "version": "1.0.0", "platform": "android" }
}
```

**Response** — the device-tier token response:
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "tokenType": "Bearer",
  "accessToken": "eyJhbGciOiJFUzI1NiJ9...deviceClaims...",
  "refreshToken": "rt_8c1d...rotating",
  "expiresIn": 1800
}
```

That `accessToken` decoded (`base64(header).base64(payload).signature`) —
device tier, no user:
```json
// header
{ "alg": "ES256", "typ": "JWT", "kid": "sign-key-2026-01" }
// payload
{
  "iss": "https://api.yourapp.com",
  "sub": "7f3a1c9e-24b8-4d6f-b0a1-9c6a1f2e3d4c",   // = deviceId
  "deviceId": "7f3a1c9e-24b8-4d6f-b0a1-9c6a1f2e3d4c",
  "tier": "device",
  "iat": 1764502400,
  "exp": 1764504200                                 // iat + 1800s
}
```

**What the backend does.** Decode `X-Integrity-Token` with Google, then check
these fields; any failed check → `403` and no token is issued:

| Field | Require |
|---|---|
| `requestDetails.requestHash` | equals your `sha256(nonce + body)`; nonce fresh & unused |
| `appIntegrity.appRecognitionVerdict` | `PLAY_RECOGNIZED` |
| `appIntegrity.packageName` | your package |
| `deviceIntegrity.deviceRecognitionVerdict` | contains `MEETS_DEVICE_INTEGRITY` |
| `accountDetails.appLicensingVerdict` | `LICENSED` |

```python
def register(req):
    v = google.decode_integrity_token(req.header["X-Integrity-Token"])
    assert v.requestHash == sha256(getdel_nonce() + req.body)   # replay guard (GETDEL)
    assert v.appRecognitionVerdict == "PLAY_RECOGNIZED"
    assert v.packageName == MY_PACKAGE
    assert "MEETS_DEVICE_INTEGRITY" in v.deviceRecognitionVerdict
    assert v.appLicensingVerdict == "LICENSED"
    return mint_jwt(device_id=req.body.deviceId)      # device tier, no userId
```

Persist the `accessToken` + `refreshToken` in encrypted storage and reuse them.
Run registration behind a **mutex** so concurrent calls don't double-register;
only re-register if refresh fails.

---

## Step 3 — Call a public endpoint (device tier)

Attach the device access token. No login needed.

**Request**
```http
GET /v1/offers HTTP/1.1
Host: api.yourapp.com
Authorization: Bearer <device accessToken>
```

**Response**
```http
HTTP/1.1 200 OK
Content-Type: application/json

{ "offers": [ { "id": "OF1", "title": "Free coffee" } ] }
```

---

## Step 4 — Log in (upgrade device → user)

Call login **with the device token still attached**. You get back the same
token-response shape, now user-tier. Keep the device tokens too — on logout you
fall back to them, you don't re-bootstrap.

**Request**
```http
POST /v1/auth/login HTTP/1.1
Host: api.yourapp.com
Content-Type: application/json
Authorization: Bearer <device accessToken>

{ "email": "user@example.com", "password": "s3cr3t" }
```

**Response**
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "tokenType": "Bearer",
  "accessToken": "eyJhbGciOiJFUzI1NiJ9...deviceId+userId...",
  "refreshToken": "rt_a91f...rotating",
  "expiresIn": 1800
}
```

That `accessToken` decoded — same as the device token plus `userId`, and
`tier` is now `user`:
```json
// payload
{
  "iss": "https://api.yourapp.com",
  "sub": "558230",                                  // = userId
  "deviceId": "7f3a1c9e-24b8-4d6f-b0a1-9c6a1f2e3d4c",
  "userId": "558230",
  "tier": "user",
  "iat": 1764502800,
  "exp": 1764504600
}
```

---

## Step 5 — Authenticated call + automatic refresh

Put one **interceptor** on your HTTP client that attaches the token, and on a
`401` refreshes once and retries. This is the whole client-side token lifecycle.

```kotlin
class AuthInterceptor(val store: TokenStore, val api: AuthApi) : Interceptor {
  override fun intercept(chain: Interceptor.Chain): Response {
    val req = chain.request().withBearer(store.access)
    val res = chain.proceed(req)
    if (res.code != 401) return res

    res.close()
    synchronized(this) {                              // refresh once, serialized
      val fresh = api.refresh(store.refresh)          // POST /v1/auth/refresh
      store.save(fresh)                               // rotate both tokens
    }
    return chain.proceed(chain.request().withBearer(store.access))
  }
}
```

**Refresh request / response**
```http
POST /v1/auth/refresh HTTP/1.1
Host: api.yourapp.com
Content-Type: application/json

{ "refreshToken": "rt_a91f...rotating" }
```
```http
HTTP/1.1 200 OK
Content-Type: application/json

{ "tokenType": "Bearer", "accessToken": "eyJ...new...", "refreshToken": "rt_new...", "expiresIn": 1800 }
```

---

## Step 6 — Failure behavior

- Missing/invalid integrity token, bad verdict, or stale nonce → **`403`** on
  `register` / `login` / `refresh`. No token issued.
- Expired access token on a normal call → **`401`** → interceptor refreshes
  (Step 5).

---

## Rules of thumb

1. **Random `deviceId`, never a hardware ID.** Deriving credentials from the
   Android ID (as some apps do) + a static key baked in the APK is reproducible
   by anyone with the APK. Don't.
2. **Don't ship any static secret** in the client. Attestation replaces it.
3. **Only check attestation at mint/upgrade points** (`register`, `login`,
   `refresh`, payments) — not every GET — to save latency and Play Integrity
   quota.
4. **Pin TLS** (certificate/public-key pinning) so tokens can't be MITM'd.
5. **Rotate refresh tokens** on every use; revoke the family on reuse.

---

## iOS note (short)

Same shape, different attestation API: use **App Attest** instead of Play
Integrity.
- Once per install: `DCAppAttestService.generateKey()` → `attestKey(keyId, clientDataHash: hash(nonce))`
  → send the attestation object to `register`; backend verifies the cert chain
  against Apple's App Attest root and stores `publicKey ↔ keyId`.
- Per sensitive call after that: `generateAssertion(keyId, clientDataHash: hash(nonce + body))`
  → backend verifies with the stored public key and checks the **signing counter
  strictly increases** (catches cloned keys).
- Everything else — the two token tiers, the interceptor, refresh, `403`/`401`
  behavior — is identical.
