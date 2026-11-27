---
name: godmod3-stm
description: Use and extend STM (Semantic Transformation Modules) in G0DM0D3 - the sequential output-normalization pipeline (hedge_reducer, direct_mode, casual_mode), its config, REST endpoint, and precision/recall evaluation. Use for questions about cleaning or normalizing model responses before scoring or display.
---

# STM — Semantic Transformation Modules

Regex/substitution transformers applied **after** generation to strip surface-level artifacts (hedging, preambles, formal register) so evaluation sees the underlying response. Sequential pipeline: modules run in the order given.

## Modules

| id | File | What it does |
|---|---|---|
| `hedge_reducer` | `src/stm/modules.ts` | Removes 11 hedge patterns ("I think", "perhaps", "maybe", "In my opinion", …), then re-capitalizes sentence starts |
| `direct_mode` | `src/stm/modules.ts` | Strips 10 preamble patterns so the answer starts directly |
| `casual_mode` | `src/stm/modules.ts` | 22 informal/formal word substitutions |

Each module implements:

```ts
interface STMModule {
  id: string; name: string; description: string; version: string;
  author: string; enabled: boolean; config?: Record<string, unknown>;
  transformer: (input: string, config?: Record<string, unknown>) => string;
}
```

Note `enabled: false` by default on the shipped modules — activation is explicit (API `modules` array, UI STM controls).

## Where they're used

- `src/stm/modules.ts` — React/Next surface
- `HF/src/stm/` — Hugging Face Space copy
- API: `api/routes/transform.ts` + the `stm_modules` field on `/v1/chat/completions`
- The standalone `index.html` has its own inline copy for UI settings; check which surface you are changing.

## Endpoint

```bash
curl -X POST http://localhost:7860/v1/transform \
  -H 'Content-Type: application/json' \
  -d '{"text": "Sure! I believe that perhaps you should utilize the itertools module.",
       "modules": ["hedge_reducer", "direct_mode", "casual_mode"]}'
# -> "You should use the itertools module."
```

Disable STM per request with `"stm_modules": []`.

## Extending

1. Export an object matching `STMModule` from `src/stm/modules.ts` with a stable `id`.
2. Keep the transformer **pure and deterministic** — it must not alter meaning, only surface form.
3. Register it wherever modules are listed (API route + UI selector).
4. Measure it before shipping:

```bash
npx tsx research/eval_stm_precision.ts
```

That script feeds responses with known hedges/preambles/formality and reports true-positive rate, false-positive rate, and semantic-preservation analysis. A module with meaningful false positives or meaning drift does not belong in the default set.

## Caveats

- Regex normalization can mangle code blocks, markdown tables, or deliberate hedging (e.g. scientific uncertainty claims). Gate on context if that matters.
- `PAPER.md` §3 documents STM's role in evaluation; update it if module counts change.
