# ARM Python examples

[Overview](README.md) · [Trace one fact](#trace-one-fact) · [Live session](#live-session) · [Python integration](#python-integration) · [Evaluation](REPRODUCING.md) · [Coding agent plugin](https://github.com/JiaweiWang-AI/ARM-Plugin#first-install)

## Python quickstart

Run [the setup commands](README.md#python-quickstart) from the full source tree. Keep the [memory skill](skills/memorizer-memory) alongside `src/`. The first example works offline after installation.

## Trace one fact

**No API key required.** This example disables the model, records one instruction and calls the same memory commands the Memorizer uses. You supply the fact so you can inspect each write. The temporary workspace keeps line numbers and IDs predictable.

```bash
work=$(mktemp -d)
printf 'Use uv run pytest for tests.\nexit\n' | MEMORIZER_MODEL='' uv run --frozen arm --workspace "$work"

arm_memory_command() { uv run --frozen python skills/memorizer-memory/scripts/memory.py "$@" --workspace "$work"; }
arm_memory_command inspect
arm_memory_command stage-episode --content "The user chose uv run pytest." --evidence trajectory.jsonl:L1
arm_memory_command commit
arm_memory_command stage-semantic --content "Run tests with uv run pytest." --episode E-0001 --status active
arm_memory_command commit
uv run --frozen arm --workspace "$work" show-memories
```

Look for `E-0001` citing trajectory line 1 and `S-0001` citing `E-0001`. The [gate](skills/memorizer-memory/scripts/gate.py) checks evidence links. You still need to read the source to verify the claim. Each commit is independent, so a rejected semantic update leaves the earlier episode in place.

## Live session

Use the [quickstart `.env`](README.md#python-quickstart) in an isolated environment. The agents can run commands, inherit environment variables and send conversations to your provider. API charges may apply.

```bash
uv run --frozen arm
```

Try correcting a fact across turns.

1. Say “For this project we run tests with `make test`.” Wait for the command to appear in [saved memory](#inspect-a-session).
2. Say “We have switched to `uv run pytest`. The old command is obsolete.” Wait for an active fact with the new command. Check whether the old fact now points to it with `superseded_by`.
3. Type `exit`, restart in the same folder and ask “How do I run tests?” Compare the answer with the saved evidence.

## Inspect a session

Run these in a second terminal from the repository root. The example uses `../arm-demo`. To inspect another workspace, run `uv run --frozen arm --workspace PATH show-memories`. Use a fresh workspace for each project.

```bash
uv run --frozen arm doctor
uv run --frozen arm show-memories
```

`doctor` prepares the workspace and prints paths. It skips provider checks. `show-memories` prints the current file, which can be empty until the first write.

| Path inside the workspace | What to look for |
| --- | --- |
| `data/trajectory/trajectory.jsonl` | Original instructions and replies |
| `memory/Memories.md` | Events, facts, status and evidence references |
| `memory/diffs/latest.diff.md` | Most recent semantic update |
| `memory/ledger/memory_ledger.jsonl` | Committed changes |

### Troubleshooting

- **Only echoes the prompt.** Check `MEMORIZER_MODEL`. An empty value starts the offline echo agent and prints `Reasoner placeholder`. ARM reads `.env` from the current directory. Exported variables take precedence.
- **Memory stays empty.** Keep the CLI open. The model decides what to save. To inspect a run, start with `DEBUG=true uv run --frozen arm` and check `runtime/logs/` in the workspace. Logs may contain private data.
- **A recent change is missing.** The background write can finish after the answer. Exiting can interrupt it, and overlapping turns can miss a change. Inspect `memory/Memories.md` directly.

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

In the [Python chat loop](README.md#use-arm-in-python), replace the `chat = ...` line with the following after constructing your LangChain agent as `my_agent`.

```python
chat = arm.ReasonerSession(paths, agent=my_agent)
```

Keep the model and worker setup for the background Memorizer. Use one session per conversation. The wrapper maintains turn history and sends memory context to your agent. To let it inspect the full evidence on demand, give it a tool that reads the workspace. Wait for any required write before `loop.stop()`.

## How ARM works

The [runtime](src/memorizer_agent/agents/sessions.py) records a trajectory while the Memorizer processes new turns. An episode records the decision to change the test command. A semantic entry captures which command is current. The [context injector](src/memorizer_agent/runtime/context.py) supplies recent changes on subsequent turns.

## Evaluation

Follow the [data checks](REPRODUCING.md#get-the-data) and run either [LoCoMo](REPRODUCING.md#locomo) or [LongMemEval](REPRODUCING.md#longmemeval). [Inspect predictions and compare scores](REPRODUCING.md#compare-with-the-paper).

### Evaluation scope

The runners use fixed histories. See [experiment coverage](REPRODUCING.md#scope) for the protocols required by other paper tables and the [plugin examples](https://github.com/JiaweiWang-AI/ARM-Plugin/blob/main/examples/README.md) for live harnesses.
