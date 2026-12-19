# ARM: Asynchronous Reasoner-Memorizer

[**Project**](https://jiaweiwang-ai.github.io/ARM/) · [**Interactive demo**](https://jiaweiwang-ai.github.io/ARM/#playground) · [**Quick start**](#python-quickstart) · [**Examples**](USAGE.md) · [**Evaluation**](#evaluation) · [**Coding agent plugin**](#coding-agent-plugin) · [**Citation**](#citation)

**Memory in the Background: Asynchronous Reasoner-Memorizer Framework for Long-Horizon Agents** · KDD 2027

Jiawei Wang<sup>&#42;</sup>, Mianjia Huang, Zheqi Lv, Yuquan Le, Junfeng Fang, Ziyuan Wang, Qiwei Ma, Shaozu Yuan, Xueqi Li<sup>&#42;</sup>, Zhe Quan, Tat-Seng Chua<br>
<sup>&#42;</sup>Corresponding authors

ARM lets an agent work on the next task while a second model updates long-term memory. The **Reasoner** acts, the **Memorizer** turns interactions into events and facts, and the **Harness** checks source links and passes changes back to the Reasoner.

[![Figure 2. The Reasoner answers a weather request while the Memorizer builds source-linked memories in the background.](assets/arm-architecture.png)](assets/arm-architecture.png)

*Figure 2 from the paper. [Step through the example](https://jiaweiwang-ai.github.io/ARM/#playground).*

## Getting started

| I want to… | Start here |
| --- | --- |
| Explore the paper's implementation | [Python quickstart](#python-quickstart) and [a local memory write](USAGE.md#trace-one-fact) |
| Use my own Python agent | [Run the LangChain example](USAGE.md#python-integration) |
| Evaluate ARM on conversation history | [LoCoMo and LongMemEval](USAGE.md#evaluation) |
| Give Codex or Claude Code project memory | [Install ARM-Plugin](https://github.com/JiaweiWang-AI/ARM-Plugin#quick-start) |

### Python quickstart

Use [uv](https://docs.astral.sh/uv/) from a full checkout. The commands below use Python 3.13 and the committed dependency lockfile. For the offline check, start in a clean shell with no model configured.

```bash
git clone https://github.com/JiaweiWang-AI/ARM.git
cd ARM
uv sync --frozen --python 3.13
printf 'hello\nexit\n' | uv run --frozen arm --workspace ../arm-workspace
```

Expect `Reasoner placeholder: hello`. This records a turn locally. To see a fact pass through the source checks without an API key, [trace one fact](USAGE.md#trace-one-fact). For automatic background updates, [configure a model](USAGE.md#live-session).

> The live agents can execute shell commands and inherit credentials. Run in an isolated environment with a clean workspace and only the credentials you need.

### Coding agent plugin

[ARM-Plugin](https://github.com/JiaweiWang-AI/ARM-Plugin) is a separate TypeScript application of ARM. Keep your existing coding agent, its tools and its model. After [one-time setup](https://github.com/JiaweiWang-AI/ARM-Plugin#first-install), run one command from the project you want Codex to remember.

```bash
node "$HOME/ARM-Plugin" install codex --scope workspace
```

For Claude Code, replace `codex` with `claude`. The plugin uses its own storage and model settings. Python evaluations run independently of the plugin.

## Evaluation

These two runners build memory from the supplied history, then answer questions independently. Start with [one sample](USAGE.md#evaluation) before running a full dataset.

| Dataset | Runner | Output |
| --- | --- | --- |
| [LoCoMo](https://github.com/snap-research/locomo) | [eval/locomo](eval/locomo/run.py) | Token F1 and BLEU-1 |
| [LongMemEval](https://github.com/xiaowu0162/longmemeval) | [eval/longmemeval](eval/longmemeval/run.py) | Binary LLM-judge accuracy |

See [evaluation scope](USAGE.md#evaluation-scope) for the available protocols and [paper results](https://jiaweiwang-ai.github.io/ARM/#results) for the full set of comparisons.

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
