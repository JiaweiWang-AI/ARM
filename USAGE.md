# ARM Python guide

[Back to the project](README.md)

## Python quickstart

Run the research implementation with **Python 3.11+** and [uv](https://docs.astral.sh/uv/). No plugin installation is needed.

```bash
git clone https://github.com/JiaweiWang-AI/ARM.git
cd ARM
uv run arm --workspace ../arm-workspace
```

**Without a model**, type `hello` to see `Reasoner placeholder: hello`, then `exit`. This checks the CLI and records the exchange without generating memories.

**For a live session**, set `OPENAI_API_KEY` in your environment and select a tool-capable model. Add a line like this to `.env` in the repository root, then rerun the last command.

```dotenv
MEMORIZER_MODEL=openai:gpt-4o-mini
```

For another OpenAI-compatible endpoint, set `OPENAI_BASE_URL` and replace `gpt-4o-mini` with your model ID.

> [!IMPORTANT]
> The Python agents can run local shell commands and inherit environment variables. Use an isolated environment with only the credentials needed for this run. Keep private data out of the workspace and use a fresh workspace for unrelated tasks.

## Inspect a session

```bash
uv run arm --workspace ../arm-workspace doctor
uv run arm --workspace ../arm-workspace show-memories
```

The workspace stores the raw interaction log in `data/trajectory/trajectory.jsonl`, the memory entries in `memory/Memories.md`, and semantic changes in `memory/diffs/latest.diff.md`.

## Python integration

Supply an existing `my_agent` whose `invoke({"messages": [...]})` returns a dictionary with a `messages` list ending in an assistant response. Run from the repository root with the live model configured.

```python
from pathlib import Path
from memorizer_agent.agents import sessions as arm
from memorizer_agent.config import build_chat_model, load_config
from memorizer_agent.paths import WorkspacePaths

paths = WorkspacePaths(Path("../agent-workspace").resolve())
paths.ensure()
chat = arm.ReasonerSession(paths, agent=my_agent)
model = build_chat_model(load_config())
plugin = arm.create_background_memorizer_plugin(paths, model)
loop = arm.BackgroundMemorizerLoop(plugin)
loop.start()
try:
    while text := input("> "):
        print(chat.ask(text))
finally:
    loop.stop()
```

Keep the loop running while the agent works. Stopping it does not guarantee that the last exchange has been processed.

## How ARM works

Suppose your team switches its test command from `make test` to `uv run pytest`. ARM keeps the earlier decision for context while giving the agent the current command.

| Memory layer | What happens in this example |
| --- | --- |
| Trajectory | Records both messages in order. |
| Episodic | Links each decision to the conversation lines that support it. |
| Semantic | Marks `make test` as superseded and `uv run pytest` as active. |
| Working | Gives the Reasoner the new command and lets it look up why it changed. |

In the [interactive runtime](src/memorizer_agent/agents/sessions.py), the Memorizer processes only new interactions. The [Harness](skills/memorizer-memory/scripts/gate.py) checks source links and commits events before the facts that cite them. The [context injector](src/memorizer_agent/runtime/context.py) passes semantic changes to the Reasoner.

## Evaluation

Configure a live model and place the [LoCoMo](https://github.com/snap-research/locomo) or [LongMemEval](https://github.com/xiaowu0162/longmemeval) JSON file in `../datasets/`. Each command selects **one sample**, which may include many sessions and incur API charges.

```bash
uv run python -m eval.locomo.run \
  --dataset ../datasets/locomo10.json \
  --run-name locomo-test --output-dir ../arm-results --limit 1
```

```bash
uv run python -m eval.longmemeval.run \
  --dataset ../datasets/longmemeval_s_cleaned.json \
  --run-name long-test --output-dir ../arm-results --limit 1
```

Both scripts build memory from the sample history before answering each question independently. The [LoCoMo runner](eval/locomo/run.py) reports token F1 and BLEU-1. The [LongMemEval runner](eval/longmemeval/run.py) reports binary LLM-judge accuracy. See the [scoring functions](eval/common.py) and [judge prompt](eval/longmemeval/prompts.py) for the exact rules.

These are general ARM evaluation scripts. The full baseline suite, AgentMemoryBench streaming runner, cumulative-horizon experiments, and original logs are outside the scope of these scripts. See the [paper results](https://jiaweiwang-ai.github.io/ARM/#results) for those comparisons.

<details>
<summary>Options and output files</summary>

| Scope | Options |
| --- | --- |
| Both | `--model`, `--session-batch-size`, `--qa-workers`, `--limit`, `--resume` |
| LoCoMo | `--categories 1,2,3,4` (default), `--sample-ids` |
| LongMemEval | `--question-types`, `--question-ids`, `--sample-workers`, `--judge-model` (defaults to the agent model) |

Remove `--limit 1` for the full dataset and choose a new `--run-name`. Use `--resume` only with unchanged data and settings. Run either module with `--help` to see all options.

The examples write `summary.json`, `samples/`, and `workspaces/` under `../arm-results/<benchmark>/<run-name>/`. If you omit `--output-dir`, the default is `eval/results/`. Keep outputs private, including trajectories, reference answers, model responses, and any additional logs enabled with `DEBUG=true`.

</details>
