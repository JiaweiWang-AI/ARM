# ARM: Asynchronous Reasoner-Memorizer

[**Run ARM**](#python-quickstart) · [**Python example**](#use-arm-in-python) · [**Method**](#how-arm-works) · [**Experiments**](#evaluation) · [**Reproduction guide**](REPRODUCING.md) · [**ARM-Plugin**](#coding-agent-plugin) · [**Project**](https://jiaweiwang-ai.github.io/ARM/) · [**Citation**](#citation)

**Memory in the Background: Asynchronous Reasoner-Memorizer Framework for Long-Horizon Agents** · KDD 2027

Jiawei Wang, Mianjia Huang, Zheqi Lv, Yuquan Le, Junfeng Fang, Ziyuan Wang, Qiwei Ma, Shaozu Yuan, Xueqi Li, Zhe Quan, Tat-Seng Chua

ARM gives an agent persistent memory across conversations. The **Reasoner** answers your prompt while the **Memorizer** updates long-term memory in the background. Both use a language model you configure. There are no ARM weights to download.

**Already using Codex CLI or Claude Code?** [Add ARM to your project in three commands](#coding-agent-plugin).

## Python quickstart

Install [uv](https://docs.astral.sh/uv/) and [ripgrep](https://github.com/BurntSushi/ripgrep#installation). ARM requires Python 3.11+. The example uses Python 3.13 and the committed dependency lockfile.

```bash
git clone https://github.com/JiaweiWang-AI/ARM.git
cd ARM
uv sync --frozen --python 3.13
```

Create a local `.env` in the repository root. Replace `your-api-key` with your key. This example uses [GPT-5.4 mini](https://developers.openai.com/api/docs/models/gpt-5.4-mini) for both the Reasoner and the Memorizer.

```dotenv
OPENAI_API_KEY=your-api-key
MEMORIZER_MODEL=openai:gpt-5.4-mini
MEMORIZER_WORKSPACE=../arm-demo
```

**Start ARM** from the repository root in an isolated environment. The agents can execute shell commands and send conversation data to the provider. API charges may apply. Keep `.env` and the workspace private.

```bash
uv run --frozen arm
```

<details>
<summary>Use a different model or endpoint</summary>

- Use a Chat Completions endpoint with tool calling. Put each setting on its own line in `.env`. Set `OPENAI_BASE_URL` to the provider's API root and use its matching key. Omit the URL for OpenAI. If you copied [`.env.example`](.env.example), remove the example URL or replace it before running.
- For an OpenAI-compatible endpoint, keep the `openai:` prefix. If your [Model Studio endpoint](https://www.alibabacloud.com/help/en/model-studio/compatibility-of-openai-with-dashscope) offers Qwen3.5-Plus as `qwen3.5-plus`, use `MEMORIZER_MODEL=openai:qwen3.5-plus`. Check the [paper settings](REPRODUCING.md#configure-models) before comparing scores.
- Shell variables override `.env`. If you see `Reasoner placeholder`, check `MEMORIZER_MODEL` and restart ARM. For a key-free walkthrough, [trace a fact manually](USAGE.md#trace-one-fact).

</details>

### Check memory across sessions

**Session 1.** At the `>` prompt, enter `Remember that the nightly build for Project Atlas is called Marigold.`

Leave ARM open. In a second terminal, from the same checkout, run the command below. The background write can finish after the reply, so run the check again if the output is empty.

```bash
uv run --frozen arm show-memories
```

Check for an active fact and its supporting episode. The wording and IDs can vary.

```text
[E-0001] The user named the Atlas nightly build Marigold. [Evidence: trajectory.jsonl:L1]
[S-0001 active] The nightly build for Project Atlas is called Marigold. [Evidence: Memories.md:E-0001@L4]
```

**Session 2.** Once the fact is saved, type `exit` in the first terminal. Run `uv run --frozen arm` again in the same workspace. Ask `What is the nightly build for Project Atlas called? Reply with just the name.` Expect **Marigold**.

Run `uv run --frozen arm doctor` to see the workspace and memory skill paths. Use `--workspace PATH` before the subcommand to inspect a different workspace.

## How ARM works

[![Figure 2. The Reasoner answers a weather request while the Memorizer builds source-linked memories in the background.](assets/arm-architecture.png)](assets/arm-architecture.png)

*Figure 2. The Harness checks evidence links and sends memory updates to the Reasoner. [Step through the weather example](https://jiaweiwang-ai.github.io/ARM/#playground).*

### From a conversation to a memory

| Memory | What it holds | Where to look |
| --- | --- | --- |
| Trajectory | The original user instruction and agent reply | `data/trajectory/trajectory.jsonl` |
| Episodic | An event linked to the original turn, such as `E-0001` | `memory/Memories.md` |
| Semantic | A fact with a status and supporting evidence, such as `S-0001` | `memory/Memories.md` |
| Working | The current conversation, memory updates and retrieved evidence | [Reasoner session](src/memorizer_agent/agents/sessions.py) |

### Method and code

1. **Incremental compression.** The [background Memorizer](src/memorizer_agent/agents/sessions.py) processes new turns and proposes events, facts or corrections using the [memory skill](skills/memorizer-memory/SKILL.md).
2. **Provenance verification.** The [Harness gate](skills/memorizer-memory/scripts/gate.py) validates structure and evidence links before committing updates. Follow `S-0001` to `E-0001` and then to line 1 of the trajectory.
3. **Delta synchronization.** The [context injector](src/memorizer_agent/runtime/context.py) supplies the latest semantic changes from `memory/diffs/latest.diff.md`. The Reasoner can read individual episodes when it needs more detail.

## Use ARM in Python

Save this as `chat.py` in the repository root. Close the CLI first so only one process is writing to the workspace. Run `uv run --frozen python chat.py` with the same `.env`. Press Enter on an empty line to stop.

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

Wait for pending writes before stopping. See the [LangChain integration](USAGE.md#python-integration) to use your own agent.

## Evaluation

[Download and verify the datasets](REPRODUCING.md#get-the-data) in `../datasets`. Both runners build memory from a fixed history and then answer questions independently. They use the model in `.env` by default. Even one sample can require many API calls.

### LoCoMo

The [LoCoMo runner](eval/locomo/run.py) reports token F1 and BLEU-1. This trial selects the 13 open-domain questions in the first conversation. [Tables 3 and 8](REPRODUCING.md#locomo) use all four categories.

```bash
uv run --frozen python -m eval.locomo.run \
  --dataset ../datasets/locomo10.json --categories 3 --limit 1 \
  --output-dir ../arm-results --run-name locomo-demo
```

### LongMemEval

The [LongMemEval runner](eval/longmemeval/run.py) scores each answer with a binary LLM judge. This trial uses one question and its history from **S**. [Table 9](REPRODUCING.md#longmemeval) uses **M** with GPT-4o-mini.

```bash
uv run --frozen python -m eval.longmemeval.run \
  --dataset ../datasets/longmemeval_s_cleaned.json --limit 1 \
  --output-dir ../arm-results --run-name long-demo
```

<details>
<summary>Model, selection and concurrency options</summary>

| Option | Default | Purpose |
| --- | --- | --- |
| `--model` | `MEMORIZER_MODEL` | Set the model for both agents |
| `--judge-model` | Agent model | Override the LongMemEval judge |
| `--categories` / `--sample-ids` | `1,2,3,4` / all | Select LoCoMo categories or conversations |
| `--question-types` / `--question-ids` | All supported | Select LongMemEval types or questions |
| `--limit` | All samples | Cap the number of samples after filtering |
| `--session-batch-size` | 1 | Sessions per memory update |
| `--qa-workers` | 1 | Concurrent questions within a sample |
| `--sample-workers` | 1 | Concurrent LongMemEval samples |
| `--resume` | Off | Continue a run with identical data and settings |

</details>

### Results

The examples write to `../arm-results/<benchmark>/<run-name>/`. Start with `summary.json`, then inspect a prediction and the evidence behind it.

```text
summary.json
samples/<id>/sample.json
samples/<id>/qa-0001-<question-id>.json
workspaces/<id>/memory/Memories.md
workspaces/<id>/data/trajectory/trajectory.jsonl
```

Use a fresh `--run-name` when changing settings. For troubleshooting, set `DEBUG=true` in `.env` before launching the runner. Logs can contain conversation data and model responses. Keep them private.

[Compare scores with the paper](REPRODUCING.md#compare-with-the-paper) · [Check which experiments are covered](REPRODUCING.md#scope) · [View paper results](https://jiaweiwang-ai.github.io/ARM/#results)

## Coding agent plugin

[**ARM-Plugin**](https://github.com/JiaweiWang-AI/ARM-Plugin) adds project memory to an existing coding agent through hooks. Your agent keeps its model, tools and control loop. You can install it without the Python research environment.

With Git, Node.js 22.15+ and npm, run these commands **from the root of a trusted project**. For Claude Code, change `codex` to `claude` on the last line. Append `--dry-run` to preview the hook changes.

```bash
git clone https://github.com/JiaweiWang-AI/ARM-Plugin.git "$HOME/ARM-Plugin" &&
npm --prefix "$HOME/ARM-Plugin" run setup &&
node "$HOME/ARM-Plugin" install codex --scope workspace
```

1. Keep the plugin checkout in place. Configure the Memorizer model and API key in the [plugin dashboard](https://github.com/JiaweiWang-AI/ARM-Plugin#first-install). The provider may receive conversation excerpts and charge for requests. Keep `.arm/` and machine-specific hook paths out of commits.
2. Restart the agent, review the hooks and tell it “We run tests with `uv run pytest`.”
3. Once the fact appears in `.arm/memories.md`, open a new session in the same project and ask “How do we run tests?”

[Check a correction across sessions](https://github.com/JiaweiWang-AI/ARM-Plugin/blob/main/examples/README.md#cross-session-check) · [Inspect memory](https://github.com/JiaweiWang-AI/ARM-Plugin#inspect-memory) · [Uninstall](https://github.com/JiaweiWang-AI/ARM-Plugin#switching-from-an-earlier-install)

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
