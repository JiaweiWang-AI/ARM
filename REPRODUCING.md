# Running the ARM evaluations

[ARM](README.md) · [Data](#get-the-data) · [LoCoMo](#locomo) · [LongMemEval](#longmemeval) · [Read scores](#compare-with-the-paper) · [Scope](#scope)

Run the ARM quality evaluations for [Tables 3, 8 and 9](https://jiaweiwang-ai.github.io/ARM/#results). Start with the LoCoMo data check. It takes a few megabytes and makes no model calls.

| Target | Input | Model in the paper | Compare |
| --- | --- | --- | --- |
| Table 3 | LoCoMo, categories 1–4 | Qwen3.5-Plus or Claude Sonnet 4.5 | F1 and BLEU-1 per category |
| Table 8 | Same LoCoMo input | GPT-4o-mini | F1 and BLEU-1 per category |
| Table 9 | LongMemEval-**M** | GPT-4o-mini | Accuracy per type and overall |

## Set up

Use Bash, curl and the [quickstart dependencies](README.md#python-quickstart). Keep `src/`, `skills/` and `eval/` together. Run everything from the folder containing `pyproject.toml`.

- **Zenodo archive** · Extract the complete ZIP and run `uv sync --frozen --python 3.13`.
- **GitHub** · Follow the [installation steps](README.md#python-quickstart). To match the archive, run `git checkout --detach <commit>` with the SHA in the Zenodo description before syncing. Record `git rev-parse HEAD`.

[Trace a memory without a key](USAGE.md#trace-one-fact) or check the data first. You can configure your model afterwards.

## Get the data

Use a fresh `../datasets` directory. These links pin public data revisions so two runs can use the same files. Keep the original filenames. Download only the inputs you need.

### LoCoMo data

[LoCoMo](https://github.com/snap-research/locomo) supplies ten conversations. The default categories include 1,540 questions across 272 sessions. They exclude adversarial questions. The 1,380 questions in Table 5 belong to a separate AgentMemoryBench streaming evaluation.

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

Use the [quickstart `.env`](README.md#python-quickstart). Run in isolation. Agents can execute commands and send data to your provider. Full runs can incur substantial costs. Keep workspaces, keys and logs private.

- For both agents, set `MEMORIZER_MODEL=openai:<model-id>` to a tool-capable Chat Completions model. For a compatible provider, set `OPENAI_BASE_URL` and its key in `OPENAI_API_KEY`. Use `--model` to override both agents for one evaluation.
- **Table 3** used Qwen3.5-Plus via Alibaba Bailian and Claude Sonnet 4.5 via Yunwu, both with temperature 0 and thinking enabled. Use the model ID exposed by your endpoint, for example `MEMORIZER_MODEL=openai:qwen3.5-plus` if the ID is `qwen3.5-plus`. The [client](src/memorizer_agent/config.py) leaves these settings to the provider. Verify the effective settings for both backbones.
- **Tables 8 and 9** used GPT-4o-mini via Yunwu (`MEMORIZER_MODEL=openai:gpt-4o-mini`). Label runs with other models separately. For Table 9 the judge defaults to the agent model. To change it, pass `--judge-model openai:<judge-id>` on the same endpoint. Record your choice because the paper does not identify the exact judge for this table.

Save the code revision, input hash, command, provider, model versions, decoding settings and date. Use a fresh `--run-name` for each run. The trials below are the same as in the README, so run them only once.

## LoCoMo

`--limit 1` selects one conversation. The first, `conv-26`, contains 19 sessions and 152 eligible questions. Adding `--categories 3` selects its 13 open-domain questions.

```bash
uv run --frozen python -m eval.locomo.run \
  --dataset ../datasets/locomo10.json --categories 3 --limit 1 \
  --output-dir ../arm-results --run-name locomo-demo
```

<details>
<summary>Full LoCoMo run for Table 8 or one backbone in Table 3</summary>

Set the model for the target table first. This evaluates 1,540 questions across ten conversations.

```bash
uv run --frozen python -m eval.locomo.run \
  --dataset ../datasets/locomo10.json --categories 1,2,3,4 \
  --output-dir ../arm-results --run-name locomo-full-01
```

</details>

Use `--sample-ids` to select conversations, for example `--sample-ids conv-26`. The [LoCoMo runner](eval/locomo/run.py) uses [normalized token overlap](eval/common.py). When comparing with the [upstream scorer](https://github.com/snap-research/locomo/blob/main/task_eval/evaluation.py), check stemming and category-specific rules.

## LongMemEval

`--limit 1` selects one question and its entire history. The first S question has 53 sessions. The first M question has 482. Start with S to gauge the workload.

```bash
uv run --frozen python -m eval.longmemeval.run \
  --dataset ../datasets/longmemeval_s_cleaned.json --limit 1 \
  --output-dir ../arm-results --run-name long-demo
```

<details>
<summary>Full LongMemEval-M run for Table 9</summary>

Download and verify M first. This evaluates 500 questions with long histories.

```bash
uv run --frozen python -m eval.longmemeval.run \
  --dataset ../datasets/longmemeval_m_cleaned.json \
  --output-dir ../arm-results --run-name long-m-full-01
```

</details>

Use `--question-ids` or `--question-types` for subsets. The [runner](eval/longmemeval/run.py) makes one binary [judge call](eval/longmemeval/prompts.py) per answer. The [upstream evaluator](https://github.com/xiaowu0162/LongMemEval/blob/main/src/evaluation/evaluate_qa.py) has additional type-specific rules, including a one-day tolerance for certain temporal questions.

## Runner options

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

## Compare with the paper

Open `../arm-results/<benchmark>/<run-name>/`. For the trials, look in `locomo/locomo-demo/` or `longmemeval/long-demo/` under `../arm-results/`. After an interruption, repeat the original command with `--resume`. Keep the same data and settings. The runner reuses saved predictions without checking the model.

| File | Check |
| --- | --- |
| `summary.json` | `sample_count` counts histories. `overall.total` counts evaluated questions. |
| `samples/<id>/sample.json` | Inspect `session_count`, `memory_lines`, predictions, references and per-question scores. |
| `workspaces/<id>/memory/Memories.md` | Follow evidence to `workspaces/<id>/data/trajectory/trajectory.jsonl`. If nothing was saved, the memory file can be absent. |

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

- **Table 8** reports the equal-weight average of the four category F1 scores in the text. The values 40.6, 30.6, 39.5 and 30.2 give 35.2. The runner's `overall.mean_f1` weights each question equally.
- **Table 9** reports accuracy rounded to whole percentages. Compare `overall.accuracy` across all 500 questions. Use the M split for this comparison.

## Scope

The [evaluation harness](eval/common.py) builds memory before answering questions. Each question gets a fresh Reasoner that can consult memory and the source transcript. The [live CLI](USAGE.md#live-session) runs the Memorizer in the background.

This release provides the ARM quality evaluations above. Original logs and baseline sweeps are unavailable here. Cost measurements, ablations (Table 4), AgentMemoryBench streaming latency (Table 5), backbone sweep (Table 6), cumulative horizons (Table 7), memory audit (Table 10) and repeated judging on 30 fixed questions (Table 11) require separate artifacts or protocols. The [coding agent plugin](https://github.com/JiaweiWang-AI/ARM-Plugin) has its own runtime and can be tested [across sessions](https://github.com/JiaweiWang-AI/ARM-Plugin/blob/main/examples/README.md#cross-session-check).
