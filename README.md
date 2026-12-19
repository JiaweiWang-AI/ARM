# ARM: Asynchronous Reasoner-Memorizer

[**Method**](#method) · [**Run ARM**](#python-quickstart) · [**Python API**](#use-arm-in-python) · [**Experiments**](#evaluation) · [**ARM-Plugin**](https://github.com/JiaweiWang-AI/ARM-Plugin) · [**Project**](https://jiaweiwang-ai.github.io/ARM/) · [**Citation**](#citation)

**Memory in the Background: Asynchronous Reasoner-Memorizer Framework for Long-Horizon Agents** · KDD 2027

Jiawei Wang, Mianjia Huang, Zheqi Lv, Yuquan Le, Junfeng Fang, Ziyuan Wang, Qiwei Ma, Shaozu Yuan, Xueqi Li, Zhe Quan, Tat-Seng Chua

ARM gives language agents persistent memory for long-running tasks and across sessions.

<a name="how-arm-works"></a>

## Method

### Reasoning–Memory Decoupling

Task reasoning and memory maintenance compete for limited space when they share a context. In ARM, the **Reasoner** acts and answers in the foreground. The **Memorizer** maintains memory in a separate context, so the Reasoner can continue while updates are pending. A deterministic **Harness** logs interactions, checks proposed updates, and passes memory changes to the Reasoner.

[![Figure 2. The Reasoner answers a weather request while the Memorizer builds source-linked memories in the background.](assets/arm-architecture.png)](assets/arm-architecture.png)

*Figure 2. The Reasoner looks up the travel destination, checks the weather, and answers the user (①). The Harness records each interaction, including the weather tool’s response, `Sunny` (②). [Try the interactive demo](https://jiaweiwang-ai.github.io/ARM/#playground).*

### Hierarchical Memory

| Layer | What it stores | Who can read it |
| --- | --- | --- |
| Trajectory | Chronological observations and actions | Both agents |
| Episodic memory | Append-only event summaries linked to the original trajectory | Both agents |
| Semantic memory | Source-linked facts with statuses such as active or superseded | Both agents |
| Working memory | The Reasoner’s task history, recent changes, and retrieved evidence | Reasoner |

### Runtime Modules

**③–④ [Incremental Compression](src/memorizer_agent/agents/sessions.py)**. The Memorizer uses the [memory skill](skills/memorizer-memory/SKILL.md) to turn new interactions into episodes. It then proposes facts or revises their status. In Figure 2, the request and lookup episodes support the fact that the destination is sunny.

**⑤ [Provenance Verification](skills/memorizer-memory/scripts/gate.py)**. The Harness checks the structure of each update and verifies that its evidence references resolve. Only updates that pass these checks are committed.

**⑥ [Delta Synchronization](src/memorizer_agent/runtime/context.py)**. The Harness sends only changed semantic entries to working memory for later reasoning steps. The Reasoner can retrieve the supporting episodes and original records as needed.

## Python quickstart

Both agents use your configured model. No ARM weights are required.

**For Codex CLI or Claude Code**, [install ARM-Plugin](#coding-agent-plugin) directly in your project. It runs independently of the Python implementation.

Install [uv](https://docs.astral.sh/uv/) and [ripgrep](https://github.com/BurntSushi/ripgrep#installation). ARM requires Python 3.11+ and this example uses 3.13. From a Zenodo ZIP, run only the last line in the folder containing `pyproject.toml`.

```bash
git clone https://github.com/JiaweiWang-AI/ARM.git
cd ARM
uv sync --frozen --python 3.13
```

Create `.env` in the repository root from [`.env.example`](.env.example) and set your key. This example uses [GPT-5.4 mini](https://developers.openai.com/api/docs/models/gpt-5.4-mini).

```dotenv
OPENAI_API_KEY=your-api-key
MEMORIZER_MODEL=openai:gpt-5.4-mini
MEMORIZER_WORKSPACE=../arm-demo
```

[Other models and providers](REPRODUCING.md#configure-models) · [Offline example without an API key](USAGE.md#trace-one-fact)

**Start ARM** in an isolated environment. Agents can execute shell commands and send data to your provider. API charges may apply. Keep `.env` and your workspace private.

```bash
uv run --frozen arm
```

### Check memory across sessions

**First session.** At the `>` prompt, enter `Remember that the nightly build for Project Atlas is called Marigold.`

Leave ARM open. In a second terminal in the same folder, check for the saved fact.

```bash
uv run --frozen arm show-memories
```

The background write can finish after the reply. Repeat the check until an active fact appears. Wording and IDs can vary.

```text
[E-0001] The user named the Atlas nightly build Marigold. [Evidence: trajectory.jsonl:L1]
[S-0001 active] The nightly build for Project Atlas is called Marigold. [Evidence: Memories.md:E-0001@L4]
```

**Second session.** Type `exit` in the first terminal, then restart with `uv run --frozen arm`. Ask `What is the nightly build for Project Atlas called? Reply with just the name.` Expect **Marigold**.

[Inspect memory](USAGE.md#inspect-a-session) · [Troubleshooting](USAGE.md#troubleshooting) · [Connect a LangChain agent](USAGE.md#python-integration)

## Use ARM in Python

The [CLI](src/memorizer_agent/cli.py) runs `ReasonerSession.ask()` in the foreground and `BackgroundMemorizerLoop` in a worker thread.

<details>
<summary>Run a Python chat loop with both agents</summary>

Close the CLI first. Save the example as `chat.py` in the repository root and run `uv run --frozen python chat.py` with the same `.env`. Wait for pending writes, then press Enter on an empty line to stop.

```python
from memorizer_agent.agents import sessions as arm
from memorizer_agent.config import build_chat_model, load_config
from memorizer_agent.paths import WorkspacePaths

config = load_config()
paths = WorkspacePaths(config.workspace)
paths.ensure()
model = build_chat_model(config)
chat = arm.create_reasoner_session(paths, model)
worker = arm.create_background_memorizer_plugin(paths, model)
loop = arm.BackgroundMemorizerLoop(worker)

loop.start()
try:
    while prompt := input("> "):
        print(chat.ask(prompt))
finally:
    loop.stop()
    if loop.last_error:
        raise loop.last_error
```

</details>

## Evaluation

[Download and check the data](REPRODUCING.md#get-the-data) first. Both runners build memory from a fixed history before answering questions independently. The trials use your `.env` model and can make many API calls.

### LoCoMo

Run the 13 open-domain questions in the first conversation. [Tables 3 and 8](REPRODUCING.md#locomo) report F1 and BLEU-1 across four categories.

```bash
uv run --frozen python -m eval.locomo.run \
  --dataset ../datasets/locomo10.json --categories 3 --limit 1 \
  --output-dir ../arm-results --run-name locomo-demo
```

### LongMemEval

Try one question with its history from LongMemEval-S. [Table 9](REPRODUCING.md#longmemeval) reports LLM-judge accuracy on **LongMemEval-M**.

```bash
uv run --frozen python -m eval.longmemeval.run \
  --dataset ../datasets/longmemeval_s_cleaned.json --limit 1 \
  --output-dir ../arm-results --run-name long-demo
```

See `../arm-results/<benchmark>/<run-name>/summary.json` for the [question count and scores](REPRODUCING.md#compare-with-the-paper). [Full runs and paper settings](REPRODUCING.md) · [Experiment coverage](REPRODUCING.md#scope)

## Coding agent plugin

[ARM-Plugin](https://github.com/JiaweiWang-AI/ARM-Plugin) adds memory through project hooks. Your coding agent keeps its model, tools and control loop.

With Git, Node.js 22.15+ and npm, run this in a **trusted project**. For Claude Code, change `codex` to `claude`. Add `--dry-run` to the last line to preview the hook changes.

```bash
git clone https://github.com/JiaweiWang-AI/ARM-Plugin.git "$HOME/ARM-Plugin" &&
npm --prefix "$HOME/ARM-Plugin" run setup &&
node "$HOME/ARM-Plugin" install codex --scope workspace
```

Keep the checkout in place. [Configure the Memorizer](https://github.com/JiaweiWang-AI/ARM-Plugin#first-install), restart your agent and review the hooks (`/hooks` in Codex). Sending conversation excerpts to the model can incur charges.

[Check recall](https://github.com/JiaweiWang-AI/ARM-Plugin/blob/main/examples/README.md#cross-session-check) · [Connect a custom harness](https://github.com/JiaweiWang-AI/ARM-Plugin/blob/main/examples/README.md#python-harness)

## Citation

If you use ARM, please cite our KDD 2027 paper. See also [CITATION.cff](CITATION.cff).

```bibtex
@inproceedings{wang2027arm,
  title     = {{Memory in the Background: Asynchronous Reasoner-Memorizer Framework for Long-Horizon Agents}},
  author    = {Wang, Jiawei and Huang, Mianjia and Lv, Zheqi and
               Le, Yuquan and Fang, Junfeng and Wang, Ziyuan and
               Ma, Qiwei and Yuan, Shaozu and Li, Xueqi and
               Quan, Zhe and Chua, Tat-Seng},
  booktitle = {Proceedings of the 33rd ACM SIGKDD Conference on Knowledge Discovery and Data Mining V.1},
  series    = {KDD '27},
  year      = {2027},
  publisher = {Association for Computing Machinery},
  address   = {New York, NY, USA},
  location  = {San Jose, CA, USA},
  isbn      = {979-8-4007-3134-1},
  doi       = {10.1145/3862868.3871332},
  url       = {https://doi.org/10.1145/3862868.3871332}
}
```

## License

The ARM code is available under the [MIT License](LICENSE).
