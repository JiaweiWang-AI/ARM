# ARM: Asynchronous Reasoner-Memorizer

[**Run ARM**](#python-quickstart) · [**Python example**](#use-arm-in-python) · [**Reproduce the paper**](REPRODUCING.md) · [**ARM-Plugin**](#coding-agent-plugin) · [**Project**](https://jiaweiwang-ai.github.io/ARM/) · [**Citation**](#citation)

**Memory in the Background: Asynchronous Reasoner-Memorizer Framework for Long-Horizon Agents** · KDD 2027

Jiawei Wang, Mianjia Huang, Zheqi Lv, Yuquan Le, Junfeng Fang, Ziyuan Wang, Qiwei Ma, Shaozu Yuan, Xueqi Li, Zhe Quan, Tat-Seng Chua

ARM gives an agent persistent memory across conversations. The **Reasoner** answers your prompt while the **Memorizer** updates long-term memory in the background. Both use a language model you configure. There are no ARM weights to download.

**Already using Codex CLI or Claude Code?** [Add ARM to your project in three commands](#coding-agent-plugin).

## Python quickstart

Use Git, [uv](https://docs.astral.sh/uv/) and [ripgrep](https://github.com/BurntSushi/ripgrep#installation). Run in an isolated environment with Bash or Zsh. The agents can execute shell commands and send conversation data to your provider. API charges may apply.

```bash
git clone https://github.com/JiaweiWang-AI/ARM.git
cd ARM
uv sync --frozen --python 3.13
```

### Start both agents

If `OPENAI_API_KEY` is unset, enter your key at the hidden prompt. Check that `OPENAI_BASE_URL` points to the intended provider or leave it unset for OpenAI.

```bash
printf 'OpenAI API key: ' && read -rs OPENAI_API_KEY && export OPENAI_API_KEY && echo
```

Run the following from the repository root. This starts both agents with [GPT-5.4 mini](https://developers.openai.com/api/docs/models/gpt-5.4-mini) and stores their state in `../arm-demo`.

```bash
export MEMORIZER_MODEL=openai:gpt-5.4-mini
uv run --frozen arm --workspace ../arm-demo
```

<details>
<summary>Use a paper backbone or another provider</summary>

Choose a Chat Completions endpoint with tool calling. Set `OPENAI_BASE_URL` to the provider's API root and `OPENAI_API_KEY` to its matching key in a fresh shell. Keep the `openai:` prefix for compatible endpoints. For example, if your [Model Studio endpoint](https://www.alibabacloud.com/help/en/model-studio/compatibility-of-openai-with-dashscope) offers Qwen3.5-Plus under the ID `qwen3.5-plus`, set `MEMORIZER_MODEL=openai:qwen3.5-plus` and export it before launching ARM.

See [paper settings](REPRODUCING.md#configure-models) for model and decoding choices. If you see `Reasoner placeholder`, check that the shell running ARM has `MEMORIZER_MODEL` set.

</details>

### Check memory across sessions

**Session 1.** At the `>` prompt, enter a project decision.

```text
Remember that the nightly build for Project Atlas is called Marigold.
```

Let the Reasoner finish. Leave ARM open and run this in a second terminal from the `ARM` directory.

```bash
uv run --frozen arm --workspace ../arm-demo show-memories
```

The background write can finish after the reply. If the file is still empty, allow time for the update and run the check again. Look for an active fact linked to its source episode, like this one.

```text
[S-0001 active] The nightly build for Project Atlas is called Marigold. [Evidence: Memories.md:E-0001@L4]
```

**Session 2.** Once the fact is saved, type `exit` in the first terminal. Restart ARM there with the same workspace and ask the question below.

```bash
uv run --frozen arm --workspace ../arm-demo
```

```text
What is the nightly build for Project Atlas called? Reply with just the name.
```

Expect **Marigold**. The new session receives the latest memory update and can read `../arm-demo/memory/Memories.md`. For troubleshooting, use `../arm-demo` in the [workspace inspection commands](USAGE.md#inspect-a-session) or [trace a write without an API key](USAGE.md#trace-one-fact).

## How ARM works

[![Figure 2. The Reasoner answers a weather request while the Memorizer builds source-linked memories in the background.](assets/arm-architecture.png)](assets/arm-architecture.png)

*Figure 2. The Harness checks evidence links and sends memory updates to the Reasoner. [Step through the weather example](https://jiaweiwang-ai.github.io/ARM/#playground).*

## Use ARM in Python

The [CLI](src/memorizer_agent/cli.py) runs a foreground session and a background loop. To run them from Python, save this as `chat.py` in the repository root and run `uv run --frozen python chat.py` in the configured shell. Press Enter on an empty line to stop.

```python
from pathlib import Path
from memorizer_agent.agents import sessions as arm
from memorizer_agent.config import build_chat_model, load_config
from memorizer_agent.paths import WorkspacePaths

paths = WorkspacePaths(Path("../arm-demo").resolve())
paths.ensure()
model = build_chat_model(load_config())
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

Run one writer per workspace. Close the CLI before starting this example, and wait for pending memory writes before stopping. To use your own agent, see the [LangChain integration](USAGE.md#python-integration).

## Evaluation

Follow the [reproduction guide](REPRODUCING.md) for pinned datasets, paper models, scoring and full runs. With [LoCoMo downloaded and checked](REPRODUCING.md#locomo-data) and the model configured, try the 13 open-domain questions in the first conversation.

```bash
uv run --frozen python -m eval.locomo.run \
  --dataset ../datasets/locomo10.json --categories 3 --limit 1 \
  --output-dir ../arm-results --run-name locomo-demo
```

Read `../arm-results/locomo/locomo-demo/summary.json`. This trial covers one category from one conversation. Use a fresh run name when changing settings.

| Paper | Dataset | ARM output |
| --- | --- | --- |
| Tables 3 and 8 | [LoCoMo](REPRODUCING.md#locomo) | F1 and BLEU-1 for four question categories |
| Table 9 | [LongMemEval-M](REPRODUCING.md#longmemeval) | LLM-judge accuracy by question type and overall |

Both runners build memory from a fixed history before answering each question independently. The [scope of the release](REPRODUCING.md#scope) explains which comparisons need additional experiments, including the streaming measurements and the H5–H100 study. [View paper results](https://jiaweiwang-ai.github.io/ARM/#results).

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
