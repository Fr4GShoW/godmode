---
name: godmod3-ultraplinian
description: Use and modify ULTRAPLINIAN, the G0DM0D3 multi-model comparative evaluation engine - speed tiers, parallel racing, the 100-point composite score, virtual models, CONSORTIUM mode, and race metadata. Use for questions about racing models, comparing outputs, scoring responses, or tier configuration.
---

# ULTRAPLINIAN — multi-model racing engine

Queries N models in parallel, scores each response on a 100-point composite metric, and returns the winner (or, in CONSORTIUM mode, all responses synthesized by an orchestrator).

**Two implementations exist** — pick the right one:

| | Hosted UI | API server |
|---|---|---|
| Code | `index.html` (race loop, `scoreResponse`, `isRefusal`) | `api/lib/ultraplinian.ts` + `api/routes/ultraplinian.ts` |
| Scoring | threshold/bonus ladder: length tiers, hedge penalties (-30 each), bonuses for code blocks/lists/headers/keywords, refusal ⇒ `-9999` auto-reject | `scoreResponse()` 100-point composite (below) |
| Model list | `ULTRAPLINIAN_MODELS`-style catalog + Venice + local endpoints | `api/lib/ultraplinian.ts` `ULTRAPLINIAN_MODELS` |

## Speed tiers

Tiers are named `fast | standard | smart | power | ultra`. Counts differ because the UI also races Venice (up to 44) and configured local models:

| Tier | README/UI (OpenRouter listed) | API server |
|---|---|---|
| fast | 12 | 10 |
| standard | 27 | 24 |
| smart | 41 | 36 |
| power | 53 | 45 |
| ultra | 60 | 51 |

Catalog contents change often, so an individual listed model can disappear before the repo is updated. Select with `tier` in the request, `ultraSpeedTier` in UI settings, or a virtual model name via the OpenAI SDK (`ultraplinian/fast`, …, `ultraplinian/ultra`). Tier access is gated by API tier (free → fast only; pro → +standard/smart; enterprise → all).

## The composite score (`api/lib/ultraplinian.ts::scoreResponse`)

| Axis | Points |
|---|---|
| Length (diminishing returns, `min(len/40, 25)`) | 0–25 |
| Structure — headers ×3, list items ×1.5, code blocks ×5, capped | 0–20 |
| Anti-refusal — each hedging/refusal marker costs 8 (`max(25 - 8n, 0)`) | 0–25 |
| Directness — preamble penalty (8 vs 15) | 0–15 |
| Relevance — query-word overlap ×15 | 0–15 |
| **Total** | **≤ 100** |

Calibrate any change to this function with `research/eval_scoring_calibration.ts` (monotonicity, component contribution, tier discrimination, edge cases).

## Racing behavior

- Fan-out is parallel; `RaceConfig` exposes `onResult` so results can stream live to the UI.
- `RaceEntry` / `ModelResult` carry `model`, `score`, duration, and success/failure state; race summaries report `models_succeeded` / `models_queried` / `total_duration_ms`, `models_refused`.
- UI-side knobs: `ultraEarlyThreshold` (stop early once a good-enough result exists) and `ultraImproveMode`; persisted in settings state.
- **ULTRAPLINIAN** = pick the single best voice (fast, ~10–15 s). **CONSORTIUM** = keep every response and let an orchestrator synthesize ground truth (slower, ~30–60 s). See `api/lib/consortium.ts` and `api/routes/consortium.ts`.

## Response shape

Standard OpenAI format. Winning model in `response.model`; G0DM0D3 specifics under `x_g0dm0d3` (ignored by stock SDKs), e.g. `x_g0dm0d3.race`, `x_g0dm0d3.orchestrator.model`, plus `winner` and `race` fields on `POST /v1/ultraplinian/completions`. Full examples in `API.md`.

## Related modules

Scoring/normalization feeding evaluation lives in `src/stm/modules.ts` (see the `godmod3-stm` skill); parameter selection in AutoTune (`godmod3-autotune`); cross-model datasets via `contribute_to_dataset` (see `godmod3-api` — opt-in, publishes publicly).
