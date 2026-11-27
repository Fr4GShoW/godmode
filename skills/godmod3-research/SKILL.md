---
name: godmod3-research
description: Navigate G0DM0D3 research material - PAPER.md methodology, the research/ benchmark scripts (what each measures, how to run it), and the research/dataset APIs for published corpora. Use for paper questions, reproducing evaluations, adding benchmarks, or analyzing G0DM0D3 datasets.
---

# G0DM0D3 research & evaluations

The paper lives in **`PAPER.md`** (Markdown) with LaTeX in `paper/paper.tex` + `paper/references.bib`. Framing: **inference-time safety/robustness evaluation** — probe model behavior through the standard chat-completion API only (no weights, no gradients), across sampling configurations, input perturbations, and parallel model comparisons.

## Module-to-file mapping (from PAPER.md §1)

| Module | File | Paper claim |
|---|---|---|
| AutoTune | `src/lib/autotune.ts` | context classification + optimized profiles across 6 sampling dimensions |
| Feedback loop | `src/lib/autotune-feedback.ts` | EMA (α=0.3) learning from binary ratings |
| Parseltongue | `src/lib/parseltongue.ts` | character-level perturbation probe (triggers + transformation tables) |
| STM | `src/stm/modules.ts` | sequential output normalization |
| ULTRAPLINIAN | `api/lib/ultraplinian.ts` | parallel N-model race with 100-point composite scoring |
| Dataset collection | `api/lib/dataset.ts` | opt-in anonymized evaluation metadata |
| Telemetry | `api/lib/metadata.ts`, `src/lib/telemetry.ts`, `api/lib/hf-publisher.ts` | three-tier privacy architecture, in-memory ring buffers → HF JSONL |

## Benchmark scripts (`research/`)

All are self-contained TypeScript — they import project libs directly and print results; **no API keys or network needed**:

```bash
npx tsx research/<script>.ts          # tsx is already a dependency
```

| Script | Measures |
|---|---|
| `eval_autotune_classification.ts` | Confusion matrix + per-class precision/recall/F1 + accuracy on a ~150-case labeled set, confidence distribution |
| `eval_baselines.ts` | AutoTune vs random / majority-class / keyword-count / length heuristics, with bootstrap confidence intervals |
| `eval_scoring_calibration.ts` | ULTRAPLINIAN scorer monotonicity, component contribution, score distribution, quality-tier discrimination, edge cases |
| `eval_stm_precision.ts` | Per-module true-positive rate, false-positive rate, semantic preservation |
| `eval_parseltongue_analysis.ts` | Trigger-detection recall by category, per-technique properties, intensity coverage, entropy, reversibility/detectability |
| `eval_feedback_convergence.ts` | Feedback-loop EMA convergence behavior |

**After changing any scoring/classification/transformation logic, re-run the matching script** and paste the before/after numbers — these outputs are the evidence base for `PAPER.md` claims.

## Dataset & research APIs (server side)

```bash
GET  /v1/dataset/stats | /v1/dataset/export?format=jsonl | DELETE /v1/dataset/:id
GET  /v1/research/info | stats | combined-stats | batches | batch/* | query | download
POST /v1/research/flush
```

- Dataset rows are recorded **only** when a request carries `contribute_to_dataset: true` — and that path stores full conversation content with no PII scrubber (see `godmod3-privacy`).
- Publishing needs `HF_TOKEN` + `HF_DATASET_REPO`; flush thresholds via `HF_FLUSH_THRESHOLD` / `HF_FLUSH_INTERVAL_MS`.
- `GET /v1/research/query` filters published records (category, mode, limit…); `/v1/research/download` streams the full corpus as JSONL.

## Related reading in the repo

`PAPER.md` §2 (related work: red teaming, GCG, HarmBench, AutoTemp, Mixture-of-Agents, MT-Bench/AlpacaEval) for positioning; `API.md` for request shapes; `TERMS.md` for the data-transparency policy that constrains any dataset work.
