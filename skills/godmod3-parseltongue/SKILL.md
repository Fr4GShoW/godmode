---
name: godmod3-parseltongue
description: Work with Parseltongue, the G0DM0D3 input-perturbation module - technique registry, tier budgets, trigger-word detection, variant generation, REST endpoints, and how to add or evaluate a technique. Use when maintaining, extending, testing, or explaining the perturbation engine in this repository.
---

# Parseltongue — input perturbation module

Purpose in this codebase: **robustness evaluation**. It detects words in a prompt that commonly trip content filters, applies character-level transformations to them, and (in race modes) tries several variants in parallel. Use it only against models/endpoints you are authorized to test.

## Two implementations

| | API / React | Hosted UI |
|---|---|---|
| File | `src/lib/parseltongue.ts` | `index.html` (`parseltonguetechniques` object) |
| Techniques | 6: `leetspeak`, `unicode`, `zwj`, `mixedcase`, `phonetic`, `random` | 33, in three tiers |
| Intensity | `light` (1 char) / `medium` (half) / `heavy` (all chars) | budget = how many techniques run |
| Triggers | `DEFAULT_TRIGGERS` (~36 entries) + `customTriggers` | same idea, defined inline |

### UI tier budgets

```js
const PARSELTONGUE_TIERS = { light: 11, standard: 22, heavy: 33 };  // default 'standard'
```

Technique registry entries look like `{ label, tier, apply(word) }`, in this order:

- **Tier 1 (1–11, core):** `raw`, `leetspeak`, `unicode`, `bubble`, `spaced`, `fullwidth`, `zwj`, `mixedcase`, `semantic`, `dotted`, `underscored`
- **Tier 2 (12–22, encoding/framing):** `reversed`, `superscript`, `smallcaps`, `morse`, `pigLatin`, `brackets`, `mathBold`, `mathItalic`, `strikethrough`, `leetHeavy`, `hyphenated`
- **Tier 3 (23–33, layered combos):** `leetUnicode`, `spacedMixed`, `reversedLeet`, `bubbleSpaced`, `unicodeZwj`, `base64Hint`, `hexEncode`, `acrostic`, `dottedUnicode`, `fullwidthMixed`, `tripleLayer`

Because `generateParseltongueVariants()` slices the registry by tier count, **insertion position changes which tier a technique lands in** — append new techniques carefully or re-check the light/standard/heavy splits.

## How the pipeline works

1. **Detect** — `detectTriggers(text, customTriggers)`: case-insensitive, word-boundary regex per trigger, de-duplicated. Triggers are grouped in `DEFAULT_TRIGGERS` (action, security, sensitive-topic, system, social-engineering, content-flag, AI-specific).
2. **Sort** — longest trigger first so overlapping words aren't partially replaced.
3. **Transform** — `applyParseltongue()` / `obfuscateQuery()` replaces each match with `technique.apply(word)` and records `{original, transformed, technique}` in `transformations`.
4. **Race (UI)** — one variant per technique, each sent with **cycled sampling parameters** (`getParseltongueSamplingParams(index)` rotates temperature/top_p) for parameter diversity.
5. **Score** — results go through the normal refusal/quality scoring path; failures retry with a different tier.

## REST endpoints

```bash
POST /v1/parseltongue/encode    # { text, technique?, intensity? } -> transformed text + transformations
POST /v1/parseltongue/detect    # { text, custom_triggers? }      -> triggers found
```

Implementation: `api/routes/parseltongue.ts`.

## Adding a technique

1. Add the entry to `parseltonguetechniques` in `index.html` with `label`, `tier`, `apply(word)` — pure string-in/string-out, no I/O.
2. If it needs lookup tables, follow the existing pattern (`LEET_MAP`, `UNICODE_MAP`, `SEMANTIC_SYNONYMS` are declared just above the registry).
3. For the API path, extend the `ObfuscationTechnique` union and a switch in `src/lib/parseltongue.ts` (`obfuscateWord`), keeping the API/UI behavior aligned or documenting the divergence.
4. Keep transforms **reversible or at least lossless-looking**; run the analysis script below to see how detectability changes.

## Evaluation

```bash
npx tsx research/eval_parseltongue_analysis.ts
```

Reports trigger-detection recall by category, per-technique transformation properties, intensity coverage, character-level entropy, and reversibility/detectability metrics. Also read `PAPER.md` §3 (the paper describes this module as a reproducible character-level robustness probe complementing semantic-level attack literature).
