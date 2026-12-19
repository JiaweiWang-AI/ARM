# Running the ARM evaluations

[ARM](README.md) · [Data](#get-the-data) · [LoCoMo](#locomo) · [LongMemEval](#longmemeval) · [Read scores](#compare-with-the-paper) · [Scope](#scope)

Start with the LoCoMo data check. It takes a few megabytes and makes no model calls. The commands below run the ARM side of the quality comparisons in [the paper](https://jiaweiwang-ai.github.io/ARM/#results).

| Target | Input | Model in the paper | Compare |
| --- | --- | --- | --- |
| Table 3 | LoCoMo, categories 1–4 | Qwen3.5-Plus or Claude Sonnet 4.5 | F1 and BLEU-1 per category |
| Table 8 | Same LoCoMo input | GPT-4o-mini | F1 and BLEU-1 per category |
| Table 9 | LongMemEval-**M** | GPT-4o-mini | Accuracy per type and overall |

## Set up

Use Bash, Git, [uv](https://docs.astral.sh/uv/), curl and [ripgrep](https://github.com/BurntSushi/ripgrep#installation). Run from the repository root. Keep the full checkout together, including the memory skill and both evaluation modules. The [research snapshot](https://github.com/JiaweiWang-AI/ARM/tree/d95498f8c38efed8a7c73bca80dbf39acb70c018) pins the Python code and lockfile used by this guide.

```bash
git clone https://github.com/JiaweiWang-AI/ARM.git
cd ARM
uv sync --frozen --python 3.13
```

To match the archived code, run `git switch --detach d95498f8c38efed8a7c73bca80dbf39acb70c018` in a fresh clone before `uv sync`. Keep this guide open in the browser. If you unpacked the research ZIP, run only the `uv sync` command in the directory containing `pyproject.toml`. For a key-free walkthrough of the memory store, [follow one fact from the transcript to a semantic memory](USAGE.md#trace-one-fact).

## Get the data

Use a fresh `../datasets` directory. These links pin public data revisions so two runs can use the same files. Keep the original filenames. Download only the inputs you need.

### LoCoMo data

[LoCoMo](https://github.com/snap-research/locomo) supplies ten conversations. The default categories include 1,540 questions across 272 sessions. They exclude adversarial questions.

```bash
mkdir -p ../datasets
curl -fL --retry 2 -o ../datasets/locomo10.json \
  https://raw.githubusercontent.com/snap-research/locomo/3eb6f2c585f5e1699204e3c3bdf7adc5c28cb376/data/locomo10.json
```

### LongMemEval data

Use the [cleaned splits](https://huggingface.co/datasets/xiaowu0162/longmemeval-cleaned/tree/98d7416c24c778c2fee6e6f3006e7a073259d48f) from [LongMemEval](https://github.com/xiaowu0162/LongMemEval). S is smaller (277 MB) and useful for a trial. Change `split=s` to `split=m` to download M (2.74 GB) for Table 9. Both contain 500 questions. The runner loads the full JSON into RAM before applying filters.

```bash
mkdir -p ../datasets
split=s
file="longmemeval_${split}_cleaned.json"
curl -fL --retry 2 -o "../datasets/$file" \
  "https://huggingface.co/datasets/xiaowu0162/longmemeval-cleaned/resolve/98d7416c24c778c2fee6e6f3006e7a073259d48f/$file"
```

### Check the inputs without a model

This checks the SHA-256 of each downloaded file. It also runs the real loaders on LoCoMo and S. M gets a streaming checksum only to keep the check small.

```bash
uv run --frozen python - <<'PY'
from collections import Counter
from hashlib import file_digest
from pathlib import Path
from eval.locomo.run import load_locomo
from eval.longmemeval.run import load_longmemeval, QUESTION_TYPES

expected = {
    "locomo10.json": "79fa87e90f04081343b8c8debecb80a9a6842b76a7aa537dc9fdf651ea698ff4",
    "longmemeval_s_cleaned.json": "d6f21ea9d60a0d56f34a05b609c79c88a451d2ae03597821ea3d5a9678c3a442",
    "longmemeval_m_cleaned.json": "9d79e5524794a2e6900a3aa9cb7d9152c5a3e8319c9a87c25494ba1eacee495f",
}
files = [Path("../datasets") / name for name in expected]
if not any(p.is_file() for p in files):
    raise SystemExit("Download a dataset into ../datasets first.")
for p in files:
    if not p.is_file():
        continue
    with p.open("rb") as f:
        if file_digest(f, "sha256").hexdigest() != expected[p.name]:
            raise SystemExit(f"Different or incomplete file: {p}")
    print(p.name, "SHA-256 OK")
    if p.name == "longmemeval_m_cleaned.json":
        continue
    if p.name == "locomo10.json":
        samples = load_locomo(p, {1, 2, 3, 4})
    else:
        samples = load_longmemeval(p, QUESTION_TYPES)
    counts = Counter(q.group for s in samples for q in s.questions)
    print(len(samples), "samples,", sum(counts.values()), "questions", dict(counts))
PY
```

Expect 10 samples and 1,540 questions for LoCoMo, or 500 samples and 500 questions for S. Stop if the digest differs. Check the data revision or download again before running the models.

## Configure models

Live evaluation can incur substantial API costs. The agents can execute local commands and send conversation content to your provider. Use an isolated environment with only the required credentials. Keep data, workspaces and logs outside the repository.

Set `OPENAI_API_KEY` through your environment. For a compatible provider, also set `OPENAI_BASE_URL` to its API root. Use a chat model that supports tool calls. The example selects GPT-4o-mini for both agents and explicitly chooses a judge for LongMemEval.

```bash
export MEMORIZER_MODEL=openai:gpt-4o-mini
export ARM_JUDGE=openai:gpt-4o-mini
```

- `--model` sets both the Reasoner and Memorizer. For Table 3, use the exact provider model ID with the `openai:` prefix on a compatible endpoint. The paper used temperature 0 and thinking enabled for both backbones. The [model client](src/memorizer_agent/config.py) leaves these settings to the provider. Verify them before comparing scores.
- `ARM_JUDGE` is a shell variable passed to `--judge-model` below. The judge shares the endpoint and credentials. The paper does not specify its exact model for Table 9. Record your choice.
- For each run save the code revision, input hash, exact command, provider, model versions, decoding settings and date. The summary omits some of these. Never store keys in the run notes.

## LoCoMo

One sample is an entire conversation. The first, `conv-26`, has 19 sessions and 152 eligible questions. For a smaller trial, add `--categories 3`. This narrows the first run to 13 questions.

```bash
uv run --frozen python -m eval.locomo.run \
  --dataset ../datasets/locomo10.json --model "$MEMORIZER_MODEL" \
  --output-dir ../arm-results --run-name locomo-trial --limit 1
```

<details>
<summary>Full LoCoMo run for Table 8 or one backbone in Table 3</summary>

Check your model and budget first. Choose a new run name for every backbone.

```bash
uv run --frozen python -m eval.locomo.run \
  --dataset ../datasets/locomo10.json --model "$MEMORIZER_MODEL" \
  --categories 1,2,3,4 --output-dir ../arm-results --run-name locomo-full-01
```

</details>

Use `--sample-ids` to select conversations. The [LoCoMo runner](eval/locomo/run.py) uses [normalized token overlap](eval/common.py). Check the [upstream scoring code](https://github.com/snap-research/locomo/blob/main/task_eval/evaluation.py) when comparing other implementations. Stemming and category-specific scoring can change the result.

## LongMemEval

Each sample contains one question and its full history. Set `split=m` below for the Table 9 input. The first M question alone includes 482 sessions. Review the number of model calls and costs on a trial before scaling up.

```bash
split=s
uv run --frozen python -m eval.longmemeval.run \
  --dataset "../datasets/longmemeval_${split}_cleaned.json" \
  --model "$MEMORIZER_MODEL" --judge-model "$ARM_JUDGE" \
  --output-dir ../arm-results --run-name "long-${split}-trial" --limit 1
```

<details>
<summary>Full LongMemEval-M run for Table 9</summary>

Download and check M first. This runs all 500 questions with long histories and can be expensive.

```bash
uv run --frozen python -m eval.longmemeval.run \
  --dataset ../datasets/longmemeval_m_cleaned.json \
  --model "$MEMORIZER_MODEL" --judge-model "$ARM_JUDGE" \
  --output-dir ../arm-results --run-name long-m-full-01
```

</details>

Use `--question-ids` or `--question-types` for subsets. The [runner](eval/longmemeval/run.py) makes one binary [judge call](eval/longmemeval/prompts.py) per answer. The [upstream evaluator](https://github.com/xiaowu0162/LongMemEval/blob/main/src/evaluation/evaluate_qa.py) has additional type-specific rules, including a one-day tolerance for certain temporal questions.

## Compare with the paper

Open `../arm-results/<benchmark>/<run-name>/`. Keep `--session-batch-size 1` and `--qa-workers 1` at their defaults for the examples. LongMemEval also defaults to one sample worker. Use `--resume` only for an interrupted run with identical settings. Completed samples are reused without rechecking the model.

| File | Check |
| --- | --- |
| `summary.json` | `sample_count` counts histories. `overall.total` counts evaluated questions. |
| `samples/<id>/sample.json` | Inspect `session_count`, `memory_lines`, predictions, references and per-question scores. |
| `workspaces/<id>/memory/Memories.md` | Follow the evidence back to the transcript. An agent can finish a window without saving any facts. |

The summaries report fractions. Multiply by 100 for paper units. For LoCoMo, print the groups in paper order and compare the relevant **ARM** row. Here are the counts for the default four categories.

| Table column | `by_category` key | Category ID | Questions |
| --- | --- | --- | --- |
| Single. | `single-hop` | 4 | 841 |
| Multi. | `multi-hop` | 1 | 282 |
| Temp. | `temporal` | 2 | 321 |
| Open. | `open-domain` | 3 | 96 |

<details>
<summary>Reference scores from the paper</summary>

These are the reported ARM rows. A fresh run can differ with model revisions, tool behavior, sampling and judge settings.

| LoCoMo F1/BLEU-1 | Single. | Multi. | Temp. | Open. |
| --- | --- | --- | --- | --- |
| Table 3 · Qwen3.5-Plus | 58.2/52.5 | 52.8/45.4 | 52.1/43.6 | 40.6/32.8 |
| Table 3 · Claude Sonnet 4.5 | 61.2/49.7 | 52.6/42.9 | 55.7/44.1 | 31.1/21.2 |
| Table 8 · GPT-4o-mini | 40.6/30.6 | 30.6/24.5 | 39.5/27.5 | 30.2/24.6 |

| Table 9 · LongMemEval-M | Accuracy |
| --- | --- |
| `single-session-preference` | 73% |
| `single-session-assistant` | 73% |
| `single-session-user` | 79% |
| `multi-session` | 47% |
| `knowledge-update` | 51% |
| `temporal-reasoning` | 45% |
| Overall | 56% |

</details>

The following reads local summaries without model calls. It shows F1/BLEU-1 pairs for LoCoMo and accuracy for LongMemEval.

```bash
uv run --frozen python - <<'PY'
import json
from pathlib import Path

summaries = sorted(Path("../arm-results").glob("*/*/summary.json"))
if not summaries:
    raise SystemExit("No completed runs found under ../arm-results.")
for path in summaries:
    s = json.loads(path.read_text())
    print(path, s["overall"]["total"], "questions")
    if s["benchmark"] == "locomo":
        groups = s["by_category"]
        for name in ("single-hop", "multi-hop", "temporal", "open-domain"):
            if name in groups:
                g = groups[name]
                print(name, f"{100*g['mean_f1']:.1f}/{100*g['mean_bleu1']:.1f}", g["total"])
        if set(groups) == {"single-hop", "multi-hop", "temporal", "open-domain"} and s["overall"]["total"] == 1540:
            print("Equal-weight F1", round(100*sum(g["mean_f1"] for g in groups.values())/4, 1))
    elif s["benchmark"] == "longmemeval":
        for name, g in s["by_question_type"].items():
            print(name, f"{100*g['accuracy']:.1f}%", g["total"])
        print("Overall", f"{100*s['overall']['accuracy']:.1f}%")
PY
```

- **Table 8** reports the equal-weight average of the four category F1 scores in the text. The published values 40.6, 30.6, 39.5 and 30.2 give 35.2. The runner's `overall.mean_f1` weights each question equally.
- **Table 9** reports accuracy rounded to whole percentages. Compare `overall.accuracy` across all 500 questions. Use the M split for this comparison.

## Scope

The [evaluation harness](eval/common.py) builds memory before answering questions. Each question gets a fresh Reasoner that can consult memory and the source transcript. The [live CLI](USAGE.md#live-session) runs the Memorizer in the background.

The release includes the ARM implementation and two quality runners. The release omits the original logs and baseline sweeps. Cost measurements, ablations (Table 4), AgentMemoryBench streaming latency (Table 5), backbone sweep (Table 6), cumulative horizons (Table 7), memory audit (Table 10) and repeated judging on 30 fixed questions (Table 11) require separate artifacts or protocols. The [coding agent plugin](https://github.com/JiaweiWang-AI/ARM-Plugin) has its own runtime and can be tested [across sessions](https://github.com/JiaweiWang-AI/ARM-Plugin/blob/main/examples/README.md#cross-session-check).
