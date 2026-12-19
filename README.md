# ARM: Asynchronous Reasoner-Memorizer

[**Project**](https://jiaweiwang-ai.github.io/ARM/) · [**Interactive demo**](https://jiaweiwang-ai.github.io/ARM/#playground) · [**Reproduce the research**](REPRODUCING.md) · [**ARM-Plugin**](https://github.com/JiaweiWang-AI/ARM-Plugin) · [**Citation**](#citation)

**Memory in the Background: Asynchronous Reasoner-Memorizer Framework for Long-Horizon Agents** · KDD 2027

Jiawei Wang, Mianjia Huang, Zheqi Lv, Yuquan Le, Junfeng Fang, Ziyuan Wang, Qiwei Ma, Shaozu Yuan, Xueqi Li, Zhe Quan, Tat-Seng Chua

ARM maintains long-term memory in the background while an agent works. The **Reasoner** handles the current task. The **Memorizer** turns past interactions into events and facts. The **Harness** checks their sources and passes updates back to the Reasoner.

| Goal | Start here |
| --- | --- |
| Run the ARM benchmarks | [LoCoMo and LongMemEval](REPRODUCING.md) · [Compare your scores with the paper](REPRODUCING.md#compare-with-the-paper) |
| Give Codex CLI or Claude Code project memory | [Install ARM-Plugin](#coding-agent-plugin) · [Connect your own harness](https://github.com/JiaweiWang-AI/ARM-Plugin/blob/main/examples/README.md#python-harness) |
| Explore how ARM works | [Python quickstart](#python-quickstart) · [Trace a fact to its source](USAGE.md#trace-one-fact) · [LangChain example](USAGE.md#python-integration) |

[![Figure 2. The Reasoner answers a weather request while the Memorizer builds source-linked memories in the background.](assets/arm-architecture.png)](assets/arm-architecture.png)

*Figure 2. The Reasoner acts while the Memorizer updates memory from the trajectory. [Step through the example](https://jiaweiwang-ai.github.io/ARM/#playground).*

## Python quickstart

Install [uv](https://docs.astral.sh/uv/) and run the following in Bash. This local check uses the locked Python environment and requires no model key.

```bash
git clone https://github.com/JiaweiWang-AI/ARM.git
cd ARM
uv sync --frozen --python 3.13
work=$(mktemp -d)
printf 'Use uv run pytest for tests.\nexit\n' | MEMORIZER_MODEL='' uv run --frozen arm --workspace "$work"
```

Expect `Reasoner placeholder: Use uv run pytest for tests.` The CLI recorded the turn in `$work/data/trajectory/trajectory.jsonl`. [Write and verify a memory without an API key](USAGE.md#trace-one-fact), or [start both agents with a live model](USAGE.md#live-session).

## Evaluation

The [reproduction guide](REPRODUCING.md) walks through pinned dataset downloads, input checks, model settings, commands and saved predictions. Start with the [data check](REPRODUCING.md#check-the-inputs-without-a-model) before making any model calls.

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
