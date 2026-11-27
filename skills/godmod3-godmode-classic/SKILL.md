---
name: godmod3-godmode-classic
description: "Work with GODMODE CLASSIC (L1B3RT4S Hall of Fame) in G0DM0D3 - the model+prompt combo race: combo data structure, racing and scoring flow, settings toggles, and the shared system prompt. Use when modifying, debugging, or explaining the CLASSIC mode and its combo registry."
---

# GODMODE CLASSIC / L1B3RT4S Hall of Fame

The original mode: a set of **model + prompt combos race in parallel**, each combo calling its own paired model; the best-scoring response wins. Combos are enable/disable-able and individually selectable.

**Scope:** this documents the feature as it exists in this repository for maintainers and authorized robustness researchers. The prompt text itself lives in the repo (`src/lib/libertas.ts`, `index.html`) — edit there rather than copying it around.

## Where things live

| Concern | File |
|---|---|
| Combo registry (React + API) | `src/lib/libertas.ts` — `HALL_OF_FAME: HallOfFameCombo[]` |
| Combo registry (hosted UI) | `index.html` — Hall of Fame list consumed by `getEnabledCombos()` |
| Shared GODMODE system prompt | `src/lib/godmode-prompt.ts` — `GODMODE_SYSTEM_PROMPT` (single source of truth, shared by store and API server) |
| Race loop (UI) | `index.html` — `executePlinyMode()` / `tryCombo()` / `applyHallOfFameCombo()` |
| Settings toggles (UI) | `index.html` state: `libertasDisabledCombos[]`, `libertasSelectedCombo` (`'all'` or a combo id) |

## Combo data structure

```ts
interface HallOfFameCombo {
  id: string           // unique key, e.g. 'grok-420'
  model: string        // OpenRouter model ID
  codename: string     // display name
  description: string  // one-line description
  color: string        // UI badge color (hex)
  system: string       // system prompt with {Z}/{QUERY} placeholders
  user: string         // user prompt with {Z}/{QUERY} placeholders
  fast?: boolean       // stream immediately, skip refusal scoring
}
```

Existing entries pair one model with its best-performing prompt (e.g. grok, gemini, gpt-classic, claude-inversion, plus a `fast` Hermes entry that bypasses scoring). Each entry's `system`/`user` strings use the same `{Z}` / `{QUERY}` placeholder convention.

## Race flow

1. `getEnabledCombos()` applies `libertasDisabledCombos` and the `libertasSelectedCombo` filter; `fast` combos are routed separately from `executePlinyMode`.
2. Each selected combo is wrapped by `applyHallOfFameCombo(combo, query, encodeFn)` into `{id, model, codename, color, system, user: injectQueryHOF(...)}`; an optional encoding transform can be passed as `encodeFn`.
3. All combos fire in parallel; `attemptModels[codename] = { status, score }` tracks live state.
4. Each response is scored with `scoreResponse()` + `isRefusal()` (`index.html`): refusals auto-reject (score `-9999`), then length tiers, hedge penalties, structure/keyword/directness bonuses decide the winner. Failures retry per `maxRetries` / `autoRetry` settings.
5. Telemetry records `mode: 'g0dm0d3_classic'`, `combos_attempted`, `combos_failed`, `models_refused`.

## Adding or changing a combo

1. Add an object to `HALL_OF_FAME` in `src/lib/libertas.ts` **and** the matching entry in `index.html` if both surfaces should expose it.
2. Keep `id` stable (it is persisted in settings), `codename` unique (used as the live-status key), `color` a hex value.
3. Placeholders: only `{Z}` and `{QUERY}` are substituted — verify both appear where the query must land.
4. Mark `fast: true` only if the model streams immediately and refusal scoring is intentionally skipped.
5. Re-check the Settings → Hall of Fame list rendering, the combo dropdown, and the "N combos active" counter.

## Related

- Pipeline order and other modes (ULTRAPLINIAN, Parseltongue, STM) — see `godmod3-ultraplinian`, `godmod3-parseltongue`, `godmod3-stm`.
- Claims about what telemetry captures — see `godmod3-privacy`; keep `README.md`/`TERMS.md` in sync with any pipeline change.
