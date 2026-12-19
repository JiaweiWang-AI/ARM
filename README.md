# ARM: Asynchronous Reasoner-Memorizer

**Memory in the Background: Asynchronous Reasoner-Memorizer Framework for Long-Horizon Agents** · KDD 2027

Jiawei Wang<sup>*</sup>, Mianjia Huang, Zheqi Lv, Yuquan Le, Junfeng Fang, Ziyuan Wang, Qiwei Ma, Shaozu Yuan, Xueqi Li<sup>*</sup>, Zhe Quan, Tat-Seng Chua<br>
<sup>*</sup>Corresponding authors

[**Project page**](https://jiaweiwang-ai.github.io/ARM/) · [**Interactive demo**](https://jiaweiwang-ai.github.io/ARM/#playground) · [**Results**](https://jiaweiwang-ai.github.io/ARM/#results) · [**Coding agent plugin**](https://github.com/JiaweiWang-AI/ARM-Plugin) · [**Citation**](#citation)

ARM lets an agent keep working while a separate model updates its long-term memory. The **Reasoner** works on the current task. The **Memorizer** turns new interactions into events and facts. The **Harness** checks their source links and sends the Reasoner only what changed.

[![Figure 2. The Reasoner acts on working memory, the Memorizer builds episodic and semantic memories from the trajectory, and the Harness verifies sources and synchronizes changes.](assets/arm-architecture.png)](assets/arm-architecture.png)

*Figure 2. Follow a weather query through the six steps in the [interactive demo](https://jiaweiwang-ai.github.io/ARM/#playground).*

## Getting started

Use the [Python implementation](#python-quickstart) for research or the [plugin](#coding-agent-plugin) for an existing coding agent. They run independently.

### Coding agent plugin

With Git, Node.js and npm installed, run these three lines in a trusted project to connect **Codex CLI**. We tested Node.js 24.24.0.

```bash
git clone https://github.com/JiaweiWang-AI/ARM-Plugin.git "$HOME/ARM-Plugin" &&
npm --prefix "$HOME/ARM-Plugin" run setup &&
node "$HOME/ARM-Plugin" install codex --scope workspace
```

Keep the checkout in place. In the local dashboard, configure the Memorizer model and API key. Run `node "$HOME/ARM-Plugin" ui --open` if needed. In Codex, review the project hooks with `/hooks`. The configured provider may receive conversation excerpts.

**Try it.** Tell Codex “We run tests with `uv run pytest`.” Once the decision appears in `.arm/memories.md`, open a new session in the same project and ask “How do I run the tests?”

[Claude Code and DSH NEXT](https://github.com/JiaweiWang-AI/ARM-Plugin#other-hosts) · [Upgrading and uninstalling](https://github.com/JiaweiWang-AI/ARM-Plugin#switching-from-an-earlier-install)

### Python quickstart

Install [uv](https://docs.astral.sh/uv/) and use Python 3.11 or later.

```bash
git clone https://github.com/JiaweiWang-AI/ARM.git
cd ARM
uv run arm --workspace ../arm-workspace
```

With no model configured, type `hello` and then `exit`. The placeholder echoes your input and records the exchange. To generate memories, set `OPENAI_API_KEY` in your environment, add `MEMORIZER_MODEL=openai:gpt-4o-mini` to `.env` and rerun the last command.

> The Python agents can execute shell commands and inherit environment variables. Use an isolated workspace with only the credentials this run needs.

[Connect your own Python agent](USAGE.md#python-integration) · [Inspect stored memories](USAGE.md#inspect-a-session) · [How ARM works](USAGE.md#how-arm-works)

## Evaluation

The [evaluation guide](USAGE.md#evaluation) includes one-sample runs, dataset paths and scoring options.

| Dataset | Runner | Metrics |
| --- | --- | --- |
| [LoCoMo](https://github.com/snap-research/locomo) | [eval/locomo](eval/locomo/run.py) | Token F1 and BLEU-1 |
| [LongMemEval](https://github.com/xiaowu0162/longmemeval) | [eval/longmemeval](eval/longmemeval/run.py) | Binary LLM-judge accuracy |

The [paper results](https://jiaweiwang-ai.github.io/ARM/#results) also cover baselines, streaming and cumulative horizons. Those runners and the original logs are outside this repository.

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
