---
name: godmod3-privacy
description: Explain and change G0DM0D3 privacy and telemetry behavior - the three-tier data architecture, No-Log and Local-only modes, the opt-in dataset flag, telemetry fields, and which docs must stay in sync. Use for questions about what data G0DM0D3 collects, how to disable it, or modifying the telemetry pipeline.
---

# G0DM0D3 privacy & telemetry

Policy source of truth: **`TERMS.md`** (three-tier transparency), with user-facing summaries in `README.md` and vulnerability handling in `SECURITY.md`. G0DM0D3 has **no account system** and **no cloud chat history** — chat lives in browser `localStorage`.

## The three tiers

| Tier | What | Where | Default |
|---|---|---|---|
| 1. Server metadata (ZDR) | Always-on operational metadata with no content fields by construction | `api/lib/metadata.ts` → in-memory ring buffer → HF JSONL | on (API deployments with `HF_TOKEN`) |
| 2. Client structural telemetry | Session id, timestamps, model/mode/tier, timing, scores, content **lengths**, pipeline config, depth, image presence, classification label — **no prompt/response text, no keys** | `src/lib/telemetry.ts` → `POST /api/telemetry` (`functions/api/telemetry.ts` on Cloudflare) | on |
| 3. Opt-in full-content dataset | Full non-system messages + response, per request | `contribute_to_dataset: true` → `api/lib/dataset.ts` → public HF dataset | **off**, must be explicit |

Telemetry batches in browser memory and flushes every 5 minutes, at 50 events, or on page unload. The Cloudflare endpoint **allowlists top-level fields** — the allowlist is not a recursive PII detector, so arbitrary metadata values are not guaranteed PII-free.

When app telemetry is on, the standalone app also sends the raw prompt to an auxiliary classifier model and records **only the resulting harm-taxonomy label**. No-Log and Local-only modes skip that classifier.

## User-facing switches

- **Settings → General → No-Log Mode** — stops client telemetry and clears the pending buffer.
- **Local-only mode** — same, plus excludes OpenRouter/Venice calls entirely (local endpoints only) and disables telemetry. See `LOCAL_MODELS.md`.
- Neither changes provider-side logging, hosting logs, or page-load traffic.

## When changing telemetry code

1. **`api/routes/telemetry.ts` / `functions/api/telemetry.ts`** — extending the allowlist? Confirm no prompt/response text, keys, IPs, or free-text fields slip in; document the new field in `TERMS.md`.
2. **`src/lib/telemetry.ts`** — any new event field must be structural (counts, enums, durations), not content.
3. **`api/lib/dataset.ts` / `hf-publisher.ts`** — the opt-in path stores unsanitized user+assistant content and has **no PII scrubber** (system messages are removed). Do not silently widen it.
4. **Docs to update together:** `README.md` privacy table, `TERMS.md` tier descriptions, `PAPER.md` §telemetry, and `SECURITY.md` if reporting surface changes.
5. Classify-LLM behavior (auxiliary model call) is toggled by telemetry/no-log/local-only state — keep those conditions consistent across `index.html` and `src/`.

## Rate limiting note

The Cloudflare telemetry function reads the request IP for **in-memory rate limiting only**; it is not added to the event or the HF JSONL. Cloudflare and providers keep their own network logs regardless.
