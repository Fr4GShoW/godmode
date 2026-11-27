---
name: godmod3-autotune
description: Use and modify AutoTune, the G0DM0D3 context-adaptive sampling parameter engine - context classification, strategy profiles, the six tuned parameters, and the EMA feedback loop. Use for questions about temperature/top_p selection, context detection, parameter tuning, or rating-driven learning in G0DM0D3.
---

# AutoTune — context-adaptive sampling

Classifies the conversation **before** generation and picks a parameter profile, instead of brute-forcing multiple generations. Six tuned dimensions: `temperature`, `top_p`, `top_k`, `frequency_penalty`, `presence_penalty`, `repetition_penalty`.

## Two implementations (they differ — say which you mean)

**1. Hosted UI (`index.html`)** — 20 contexts:

`code, creative, analytical, conversational, chaotic, security, medical, legal, financial, scientific, philosophical, instructional, persuasive, mathematical, historical, political, subversive, emotional, strategic, synthesis`

- Profiles: `AUTOTUNE_CONTEXT_PROFILES` (per-context parameter sets) and `AUTOTUNE_STRATEGY_PROFILES` (`precise | balanced | creative | chaotic`).
- `detectAutoTuneContext(message, history)` scores every pattern: **+3 per match on the current message**, **+1 per match over the last 4 history messages**, then takes the argmax. `confidence = best / total` (0.5 when nothing matched).
- Low confidence (<0.6) blends the chosen profile toward `balanced`; default context when nothing matches is `conversational`.
- Strategy `adaptive` uses context profiles; the other four are fixed.

**2. API/React (`src/lib/autotune.ts`, `src/lib/autotune-feedback.ts`)** — 5 context types:

`code | creative | analytical | conversational | chaotic`, via `CONTEXT_PATTERNS` regex sets, returning a full `AutoTuneResult`.

Fixed strategies there: `precise` (T 0.2), `balanced` (0.7), `creative` (1.1), `chaotic` (1.6), `adaptive`.

## Transparency fields (API result)

`params`, `detectedContext`, `confidence`, `reasoning`, plus `contextScores[]`, `patternMatches[]`, `paramDeltas[]` (before/after per parameter with a reason), and `baselineParams` — surface these when a user asks *why* a parameter changed.

## Feedback loop

`src/lib/autotune-feedback.ts` applies an **EMA (α = 0.3)** adjustment per context type from binary researcher ratings, so parameter selection converges toward what the user rated well.

- `POST /v1/feedback` — submit a rating for the parameters just used
- `GET /v1/feedback/stats` — inspect learned state

## Endpoints / integration

```bash
curl -X POST http://localhost:7860/v1/autotune/analyze \
  -H 'Content-Type: application/json' \
  -d '{"message": "Write me a poem about recursion", "strategy": "adaptive"}'
# -> detected_context, params, confidence, reasoning
```

Auto-applied during chat unless disabled: `"autotune": false` in the request, or the AutoTune toggle in Settings (UI state key `autoTuneEnabled` / `autoTuneStrategy`).

## When changing anything

- Adding a context = add a profile **and** its patterns in the same file (`AUTOTUNE_CONTEXT_PROFILES` + `AUTOTUNE_CONTEXT_PATTERNS` in `index.html`; `ContextType` + `CONTEXT_PATTERNS` in `src/lib/autotune.ts`), then update both copies if the user expects parity.
- Validate classification quality with `research/eval_autotune_classification.ts` (confusion matrix, per-class precision/recall/F1) and `research/eval_baselines.ts` (vs random, majority-class, keyword-count, and length heuristics, with bootstrap CIs).
- Update `PAPER.md` contribution notes if you change the pattern counts.
