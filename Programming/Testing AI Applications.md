# Testing a LangGraph Application

## Unit Testing

- Call individual node functions directly for state-mutation checks
- Mock LLM responses to test graph routing

**`main.py`**
```python
from langgraph.graph import StateGraph, START, END
from typing import TypedDict
from langchain_openai import ChatOpenAI

class State(TypedDict):
    user_input: str
    category: str

llm = ChatOpenAI(model="gpt-4o-mini", temperature=0)

def classify_node(state: State) -> State:
    resp = llm.invoke(f"Classify as 'billing' or 'technical': {state['user_input']}")
    state["category"] = resp.content.strip().lower()
    return state

def billing_node(state: State) -> State:
    state["resolution"] = "Routed to billing team"
    return state

def technical_node(state: State) -> State:
    state["resolution"] = "Routed to technical support"
    return state

def route(state: State) -> str:
    return "billing" if state["category"] == "billing" else "technical"

graph = StateGraph(State)
graph.add_node("classify", classify_node)
graph.add_node("billing", billing_node)
graph.add_node("technical", technical_node)
graph.add_edge(START, "classify")
graph.add_conditional_edges("classify", route, {"billing": "billing", "technical": "technical"})
graph.add_edge("billing", END)
graph.add_edge("technical", END)
app = graph.compile()
```

**`test.py`**
```python
from unittest.mock import MagicMock, patch
from main import billing_node, route, classify_node

# State-mutation test
def test_billing_node_sets_resolution():
    state = {"user_input": "I was double charged", "category": "billing"}
    new_state = billing_node(state)
    assert new_state["resolution"] == "Routed to billing team"

# Routing test
def test_route_sends_billing_to_billing():
    assert route({"category": "billing"}) == "billing"
    assert route({"category": "technical"}) == "technical"

# Mock LLM response
@patch("main.llm")
def test_classify_node_mocked(mock_llm):
    mock_llm.invoke.return_value = MagicMock(content="billing")
    state = {"user_input": "refund please"}
    new_state = classify_node(state)
    assert new_state["category"] == "billing"
    mock_llm.invoke.assert_called_once()
```

- Spin up ephemeral Postgres TestContainers for checkpointer persistence tests

## Evals

- Evals typically run in 2 conditions:

	- When a pull request is created
	- Pull request contains changes to a `prompts/**` directory.

**.github/workflows/prompt-eval.yml**
```yaml
on:
  pull_request:
    paths: ["prompts/**"]

jobs:
  eval-gate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: pip install langfuse
      - name: Run eval against golden dataset
        env:
          LANGFUSE_PUBLIC_KEY: ${{ secrets.LF_CI_PUBLIC_KEY }}
          LANGFUSE_SECRET_KEY: ${{ secrets.LF_CI_SECRET_KEY }}
        run: python ci/eval_gate.py
```

- Evals make actual calls to an LLM and burn tokens, so we limit their execution.
- Evals run on a golden dataset. This is a a small collection of input → expected-output pairs in JSONL (JSON Lines) format. 
- The golden set is small to reduce the token usage of running evals.


```jsonl
{"input": "How do I reset my password?", "expected_output": "Go to Settings > Security > Reset Password and follow the email link."}
{"input": "I was charged twice this month", "expected_output": "Apologize, confirm the duplicate charge, and open a billing refund ticket."}
{"input": "The app crashes on startup", "expected_output": "Ask for OS and app version, then route to technical support."}
```

- Evals work by scoring. When a score falls below a particular threshold, the evals fail. The score is typically printed on the PR.
- Three kinds of evals exist: 
    - LLM Judge, 
    - Semantic Similarity, 
    - Word matching.
- A number of frameworks exist for performing evals.

### PromptFoo

- A yaml script that can be used to evaluate model response. (Note: this tool is better suited for benchmarking model)
- promptfoo exits when assertions fail
- `--pass-rate-threshold` sets the minimum aggregate pass rate.

** support_agent.txt **
```text
You are a support agent. Classify and respond to the customer's message.

Customer: {{input}}
```

** promptfooconfig.yaml **
```yaml
prompts:
  - file://prompts/support_agent.txt
providers:
    text:
        id: openai:gpt-4o # the model under test
    embedding:
        id: openai:text-embedding-3-large # embedding model for `similar`
defaultTest:
  options:
    provider: openai:gpt-4o     # the model used as LLM judge for all llm-rubric asserts. If not provided, promptfoo uses whatever provider key
tests:
  - vars:
      input: "I was charged twice this month"
    assert:
      # Word matching
      - type: contains
        value: "refund"
      # Semantic similarity
      - type: similar
        value: "We'll open a refund ticket for the duplicate charge."
        threshold: 0.8
      # LLM judge
      - type: llm-rubric
        value: "Apologizes and offers to open a billing refund ticket."
        # A per-assertion `provider can override the defaultTest judge
```

**# .github/workflows/promptfoo-eval.yml**
```yaml
on:
  pull_request:
    paths: ["prompts/**", "promptfooconfig.yaml"]

jobs:
  evaluate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "22"
      - name: Run promptfoo eval
        env:
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
        run: npx promptfoo@latest eval --pass-rate-threshold 0.9
```

### DeepEval

- DeepEval is Pytest-native.
- Each metric carries its own `threshold`
- You run a golden dataset by building an `EvaluationDataset` of `Golden` inputs.
- Model generates output for each golden, then the test file assets all three metric types (LLM judge, semantic similarity, word matching) at once.

** test_evals.py **
```python
import pytest
from deepeval import assert_test
from deepeval.dataset import EvaluationDataset, Golden
from deepeval.test_case import LLMTestCase, LLMTestCaseParams
from deepeval.metrics import GEval, AnswerRelevancyMetric
from main import app

dataset = EvaluationDataset(goldens=[
    Golden(input="I was charged twice this month",
           expected_output="Apologize and open a billing refund ticket."),
    Golden(input="The app crashes on startup",
           expected_output="Ask for OS and app version, then route to technical support."),
])

@pytest.mark.parametrize("golden", dataset.goldens)
def test_support_agent(golden: Golden):
    result = app.invoke({"user_input": golden.input})
    actual = result["resolution"]

    test_case = LLMTestCase(
        input=golden.input,
        actual_output=actual,
        expected_output=golden.expected_output,
    )

    # LLM judge
    correctness = GEval(
        name="Correctness",
        criteria="Does the actual output match the intent of the expected output?",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT, LLMTestCaseParams.EXPECTED_OUTPUT],
        threshold=0.7,
    )
    # Semantic similarity
    relevancy = AnswerRelevancyMetric(threshold=0.7)

    # assert_test fails if any metric is below its threshold
    assert_test(test_case, [correctness, relevancy])

    # Word matching
    assert "billing" in actual.lower() or "technical" in actual.lower()
```

** .github/workflows/deepeval.yml**
```yaml
on:
  pull_request:
    paths: ["prompts/**"]

jobs:
  evaluate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: pip install deepeval
      - name: Run DeepEval golden dataset
        env:
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
        run: deepeval test run test_evals.py
```

### Langfuse Experimentation

**`ci/evals.py`**

```python
from langfuse import Langfuse

def keyword_overlap_scorer(*, input, output, expected_output, **kwargs):
    expected_keywords = set(expected_output.lower().split())
    output_words = set(output.lower().split())
    overlap = len(expected_keywords & output_words) / len(expected_keywords)
    return {"name": "keyword_overlap", "value": overlap}

def exact_match_scorer(*, output, expected_output, **kwargs):
    return {"name": "exact_match", "value": 1.0 if output.strip() == expected_output.strip() else 0.0}

lf = Langfuse()
prompt = lf.get_prompt("support-agent", label="latest")  # candidate version
dataset = lf.get_dataset("golden-support-questions")

THRESHOLD = 0.85

result = dataset.run_experiment(
    name="ci-eval",
    task=lambda item: run_model(prompt, item.input),
    evaluators=[keyword_overlap_scorer, exact_match_scorer],
)

# Fail the gate: average the keyword_overlap scores across the run and exit non-zero
scores = [
    e.value
    for item in result.item_results
    for e in item.evaluations
    if e.name == "keyword_overlap"
]
avg = sum(scores) / len(scores)
print(f"keyword_overlap avg: {avg:.3f} (threshold {THRESHOLD})")

if avg < THRESHOLD:
    raise SystemExit(f"Eval gate failed: {avg:.3f} < {THRESHOLD}")
```

- `run_experiment` creates a named Dataset Run that links each item's execution trace and its scores
- The run can be viewed in the Langfuse dashboard run-comparison view
- GitHub Actions step that runs the gate and lets the exit code pass/fail the build:

```yaml
      - name: Run Langfuse eval gate
        env:
          LANGFUSE_PUBLIC_KEY: ${{ secrets.LF_CI_PUBLIC_KEY }}
          LANGFUSE_SECRET_KEY: ${{ secrets.LF_CI_SECRET_KEY }}
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
        run: python ci/evals.py   
```

Using an LLM Judge:

```python
from langchain_openai import ChatOpenAI
from langchain.prompts import ChatPromptTemplate
from langchain.output_parsers import PydanticOutputParser
from pydantic import BaseModel

class JudgeResult(BaseModel):
    score: float  # 0-1
    reasoning: str

parser = PydanticOutputParser(pydantic_object=JudgeResult)

judge_prompt = ChatPromptTemplate.from_template(
    "Compare the actual answer to the ideal answer.\n"
    "Question: {input}\nIdeal: {expected_output}\nActual: {output}\n"
    "Score correctness 0-1.\n{format_instructions}"
)

judge_llm = ChatOpenAI(model="gpt-4o-mini", temperature=0)
judge_chain = judge_prompt | judge_llm | parser

# Add langchain_correctness_scorer in the evaluators array of run_experiment
def langchain_correctness_scorer(*, input, output, expected_output, **kwargs):
    result = judge_chain.invoke({
        "input": input,
        "output": output,
        "expected_output": expected_output,
        "format_instructions": parser.get_format_instructions(),
    })
    return {"name": "correctness_langchain", "value": result.score, "comment": result.reasoning}
```

## Testing RAG

(Todo)

## Pull Requests

- If the eval score falls below the threshold, the PR automatically fails.
- If the eval score passes, a human review on the PR is still required.

