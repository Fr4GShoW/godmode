---
name: godmod3-dev
description: Set up and navigate the G0DM0D3 / GODMOD3 open-source repository - its three runtime surfaces (single-file index.html, Next.js app in src/, Express API in api/), npm scripts, and where each subsystem lives. Use when running, debugging, building, or contributing to G0DM0D3 locally.
---

# G0DM0D3 Development

G0DM0D3 ([github.com/elder-plinius/G0DM0D3](https://github.com/elder-plinius/G0DM0D3), AGPL-3.0) is an inference-time LLM research framework. It ships **three largely independent surfaces**. Identify which one the task touches before editing anything.

## Repository map

| Path | What it is |
|---|---|
| `index.html` | The standalone product: one ~810 KB vanilla HTML/CSS/JS file with all UI, logic, and styles inline. No build step. This is what godmod3.ai serves. |
| `src/` | Optional React/Next.js frontend — `src/app`, `src/components`, `src/store` (zustand), `src/lib`, `src/stm`. |
| `api/` | Optional Express + TypeScript API server — `api/server.ts`, `api/routes`, `api/lib`, `api/middleware`. OpenAI-compatible. |
| `functions/api/telemetry.ts` | Cloudflare Pages Function that receives app telemetry. |
| `research/` | Self-contained evaluation/benchmark scripts (TypeScript, run with `tsx`). |
| `HF/` | Hugging Face Space variant: its own `api/`, `src/lib`, `src/stm`, Dockerfile. |
| `paper/`, `PAPER.md` | LaTeX source and Markdown paper describing all modules. |
| `API.md`, `TERMS.md`, `LOCAL_MODELS.md`, `SECURITY.md` | API reference, data-transparency policy, local-model guide, vulnerability reporting. |

## Commands

```bash
npm install
npm run dev        # next dev   (src/ frontend)
npm run build      # next build
npm run lint       # next lint
npm run api        # tsx api/server.ts       (default port 7860)
npm run api:dev    # tsx watch api/server.ts
npm test           # (none defined - use research/ scripts instead)
python3 -m http.server 8080    # serve the standalone index.html
```

Two separate tsconfigs exist: `tsconfig.json` (Next.js) and `api/tsconfig.json` (server). Type-check the one that owns the file you changed.

## Rules of thumb

- **Most features are implemented twice.** `index.html` (canonical for the hosted app) and `src/lib` (used by the Next.js app and the API server) each carry their own copy of AutoTune, Parseltongue, scoring, and classification logic — and they differ (for example, the UI AutoTune has 20 contexts, `src/lib/autotune.ts` has 5; the UI scorer is threshold-based, `api/lib/ultraplinian.ts::scoreResponse` is a 100-point composite). **A change to one rarely carries to the other.** Confirm which surface the user cares about before editing.
- `index.html` has no bundler — all JS is inline in `<script>` blocks. Search by identifier (e.g. `generateParseltongueVariants`, `getEnabledCombos`, `AUTOTUNE_CONTEXT_PROFILES`) rather than by import path.
- Chat history and settings live in browser `localStorage`; there is no chat database. Export/import lives under Settings → Data.
- API auth is **off** unless `GODMODE_API_KEY` (or `GODMODE_API_KEYS`) is set; tiers are assigned via `GODMODE_TIER_KEYS`. Full table at the bottom of `API.md`.
- Provider keys (OpenRouter, Venice, local endpoints) are supplied per request or read from storage — never commit them.
- Docs to keep in sync when behavior changes: `README.md`, `API.md`, `PAPER.md`, `TERMS.md` (privacy claims must match code), `LOCAL_MODELS.md`.
- License is AGPL-3.0. Network-facing modifications require offering the corresponding source; report vulnerabilities per `SECURITY.md`.

## Suggested first steps for a task

1. Locate the feature: `README.md`'s feature list → the matching path above.
2. Determine the surface (hosted `index.html` vs `src/` vs `api/`).
3. Run only that surface (`python3 -m http.server`, `npm run dev`, or `npm run api`).
4. Check whether the same logic has a twin implementation that also needs the change.
