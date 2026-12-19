# ARM Python examples

[Overview](README.md) · [Trace one fact](#trace-one-fact) · [Live session](#live-session) · [Python integration](#python-integration) · [Evaluation](#evaluation)

## Python quickstart

Follow the [installation steps](README.md#python-quickstart) first. Run the examples from the repository root. If you unpacked a source archive, enter the directory containing `pyproject.toml` and run `uv sync --frozen --python 3.13`. Keep the [memory skill](skills/memorizer-memory) alongside `src/`.

## Trace one fact

**No API key required.** Start with no model in the environment or `.env`. This example records a user instruction, then calls the same memory commands the Memorizer uses. You supply the fact so you can inspect each write. The temporary workspace keeps line numbers and IDs predictable.

```bash
work=$(mktemp -d)
printf 'Use uv run pytest for tests.\nexit\n' | uv run --frozen arm --workspace "$work"

memory() { uv run --frozen python skills/memorizer-memory/scripts/memory.py "$@" --workspace "$work"; }
memory inspect
memory stage-episode --content "The user chose uv run pytest." --evidence trajectory.jsonl:L1
memory commit
memory stage-semantic --content "Run tests with uv run pytest." --episode E-0001 --status active
memory commit
uv run --frozen arm --workspace "$work" show-memories
```

Look for `E-0001` citing trajectory line 1 and `S-0001` citing `E-0001`. The two commits are separate. The [gate](skills/memorizer-memory/scripts/gate.py) can reject an invalid fact while the previously committed event remains.

## Live session

The live CLI starts a Reasoner and a background Memorizer. Use an isolated environment. Agents can run local shell commands, read files and inherit environment variables. Model requests can transmit conversation content and incur charges.

Provide `OPENAI_API_KEY` through your environment. Choose a tool-capable model supported by your account. For a compatible endpoint, set `OPENAI_BASE_URL` as well.

```bash
export MEMORIZER_MODEL=openai:gpt-4o-mini
uv run --frozen arm --workspace ../arm-live
```

1. Say “For this project we run tests with `make test`.” Check the memory file in a second terminal.
2. Once recorded, say “We have switched to `uv run pytest`. The old command is obsolete.” Allow time for the background update.
3. Type `exit`, restart with the same workspace and ask “How do I run tests?” Check both the answer and the saved sources. The model decides what to retain.

## Inspect a session

```bash
uv run --frozen arm --workspace ../arm-live doctor
uv run --frozen arm --workspace ../arm-live show-memories
```

| Path inside the workspace | What to look for |
| --- | --- |
| `data/trajectory/trajectory.jsonl` | Original instructions and replies |
| `memory/Memories.md` | Events, facts, status and evidence references |
| `memory/diffs/latest.diff.md` | Most recent semantic update |
| `memory/ledger/memory_ledger.jsonl` | Committed changes |

## Python integration

A [ReasonerSession](src/memorizer_agent/agents/sessions.py) wraps an agent with `invoke({"messages": [...]})`. The agent must return a mapping with a `messages` sequence containing its assistant response. Run this example locally with LangChain's fixed-response model to check the interface and trajectory.

```bash
uv run --frozen python - <<'PY'
from pathlib import Path
from tempfile import TemporaryDirectory
from langchain.agents import create_agent
from langchain_core.language_models.fake_chat_models import FakeListChatModel
from memorizer_agent.agents.sessions import ReasonerSession
from memorizer_agent.paths import WorkspacePaths

with TemporaryDirectory() as folder:
    paths = WorkspacePaths(Path(folder))
    paths.ensure()
    agent = create_agent(model=FakeListChatModel(responses=["Noted."]), tools=[])
    chat = ReasonerSession(paths, agent=agent)
    print(chat.ask("Run tests with uv run pytest."))
    print(len(paths.trajectory.read_text().splitlines()), "trajectory records")
PY
```

Expected output is `Noted.` followed by `2 trajectory records`. This example exercises the foreground only.

### Add the background loop

In your own application, supply `my_agent` and the model settings from [Live session](#live-session). Use one session per conversation. The wrapper owns the turn history and sends a memory context message to your agent. If you want your agent to read the full file on demand, give it a tool that can read this workspace.

```python
from pathlib import Path
from memorizer_agent.agents import sessions as arm
from memorizer_agent.config import build_chat_model, load_config
from memorizer_agent.paths import WorkspacePaths

paths = WorkspacePaths(Path("../agent-workspace").resolve())
paths.ensure()
chat = arm.ReasonerSession(paths, agent=my_agent)
model = build_chat_model(load_config())
loop = arm.BackgroundMemorizerLoop(arm.create_background_memorizer_plugin(paths, model))
loop.start()
try:
    while text := input("> "):
        print(chat.ask(text))
finally:
    loop.stop()
    if loop.last_error:
        print("Background update failed:", loop.last_error)
```

Keep the loop alive until the update you need appears. `stop()` does not flush pending work. In overlapping turns, a commit made during a response can be marked as consumed before it reaches the Reasoner. Check the full memory file when a fact matters.

## How ARM works

The [interactive runtime](src/memorizer_agent/agents/sessions.py) records a trajectory while the Memorizer processes new turns. An episode records the decision to change a test command. A semantic entry captures which command is current. The [context injector](src/memorizer_agent/runtime/context.py) supplies recent changes on subsequent turns. The [evaluation runners](#evaluation) separate memory construction from question answering.

## Evaluation

Start with the [live model settings](#live-session). Obtain the datasets from [LoCoMo](https://github.com/snap-research/locomo) or [LongMemEval](https://github.com/xiaowu0162/longmemeval). Save the JSON files at the paths below or adjust `--dataset`. Each example selects one sample, which can include many sessions and model calls.

### LoCoMo

```bash
uv run --frozen python -m eval.locomo.run \
  --dataset ../datasets/locomo10.json \
  --run-name locomo-test --output-dir ../arm-results --limit 1
```

The [runner](eval/locomo/run.py) reports token F1 and BLEU-1. For exact comparisons, check the [upstream category and stemming rules](https://github.com/snap-research/locomo/blob/main/task_eval/evaluation.py) against [this implementation](eval/common.py). Categories default to `1,2,3,4`. Use `--sample-ids` or `--categories` to narrow the run.

### LongMemEval

```bash
uv run --frozen python -m eval.longmemeval.run \
  --dataset ../datasets/longmemeval_s_cleaned.json \
  --run-name long-test --output-dir ../arm-results --limit 1
```

The [runner](eval/longmemeval/run.py) uses a [binary judge prompt](eval/longmemeval/prompts.py) across question types. The [upstream scorer](https://github.com/xiaowu0162/LongMemEval/blob/main/src/evaluation/evaluate_qa.py) has separate rules for some types, including a tolerance of one day for counts in temporal reasoning. Specify `--judge-model` to override the default agent model. Use `--question-ids` or `--question-types` to select questions.

### Inspect results

Look for `summary.json`, `samples/` and `workspaces/` under `../arm-results/<benchmark>/<run-name>/`. Check the selected IDs, stored evidence, predictions and [scoring rules](eval/common.py) before interpreting a score. Keep data, model outputs and debug logs private.

Remove `--limit 1` for a full run. Use a fresh `--run-name` when settings or data change. Use `--resume` only to continue an identical configuration. Both modules accept `--help`, `--model`, `--session-batch-size` and `--qa-workers`.

### Evaluation scope

Both runners build memory from the supplied history before answering questions independently. Record the exact model, judge, provider settings, dataset version and command for your run. The defaults alone do not specify all decoding settings used in the paper.

The release covers the core implementation and these two ARM runners. It excludes the original logs, baseline and ablation sweeps, AgentMemoryBench streaming timings, cumulative H5–H100 runs and fixed-question repeat-judge experiments. A one-sample run checks the pipeline. It cannot reproduce the full [paper results](https://jiaweiwang-ai.github.io/ARM/#results).
