---
name: godmod3-api
description: Work with the G0DM0D3 Express REST API - endpoint catalog, Bearer auth and free/pro/enterprise tiers, rate limits, OpenAI SDK compatibility, ULTRAPLINIAN/CONSORTIUM virtual models, dataset opt-in flag, and environment variables. Use for API server routes, clients, integrations, or "how do I call G0DM0D3" questions.
---

# G0DM0D3 API Server

The optional Node/Express API lives in `api/` and is documented in full in **`API.md`** — read the relevant section there for exact request/response shapes; this skill is the map.

## Run it

```bash
npm run api            # tsx api/server.ts
npm run api:dev        # watch mode
docker build -t g0dm0d3-api . && docker run -p 7860:7860 g0dm0d3-api
curl http://localhost:7860/v1/health
```

Entrypoint `api/server.ts`; routes in `api/routes/`; auth in `api/middleware/auth.ts`, rate limiting in `rateLimit.ts`, tier gating in `tierGate.ts`.

## Auth, tiers, rate limits

- Auth is **disabled when no key env var is set** (open local dev). Set `GODMODE_API_KEY` (one) or `GODMODE_API_KEYS` (comma-separated); send `Authorization: Bearer <key>`.
- Assign keys to tiers with `GODMODE_TIER_KEYS="enterprise:sk-ent-xxx,pro:sk-pro-yyy"`.

| Tier | Per minute | Per day | ULTRAPLINIAN | Research | Dataset export |
|---|---|---|---|---|---|
| free (default) | 10 | 50 | fast | none | none |
| pro | 60 | 1,000 | fast + standard + smart | read | JSON |
| enterprise | 300 | 10,000 | all tiers | full | JSON + JSONL |

Every response carries `X-RateLimit-*` headers and `X-Tier`. Gated endpoints return `403` with an upgrade payload. `GET /v1/tier` reports your limits and feature access.

## Endpoint map (details in API.md)

- **Meta**: `GET /v1/health`, `/v1/info`, `/v1/models`, `GET /v1/tier`
- **Chat**: `POST /v1/chat/completions` (OpenAI drop-in), `POST /v1/transform`
- **Racing**: `POST /v1/ultraplinian/completions`, `POST /v1/consortium/completions`
- **Modules**: `POST /v1/autotune/analyze`, `POST /v1/parseltongue/encode`, `POST /v1/parseltongue/detect`, `POST /v1/feedback`, `GET /v1/feedback/stats`
- **Dataset (opt-in)**: `GET /v1/dataset/stats`, `GET /v1/dataset/export`, `DELETE /v1/dataset/:id`
- **Research**: `GET /v1/research/info|stats|combined-stats|batches|batch/*|query|download`, `POST /v1/research/flush`

## OpenAI SDK compatibility

Point any OpenAI client at it by changing `base_url`. Provider keys go in the request: `extra_body={"openrouter_api_key": "sk-or-v1-..."}` (omit if the server has `OPENROUTER_API_KEY`).

Virtual models: `ultraplinian/fast|standard|smart|power|ultra` (race, best single voice) and `consortium/fast|standard|smart|power|ultra` (collect all responses, orchestrator synthesizes). The winner is in `response.model`; race metadata in `x_g0dm0d3.race`.

The G0DM0D3 pipeline runs transparently behind the standard interface. Disable per request:

```json
{ "godmode": false, "autotune": false, "parseltongue": false, "stm_modules": [] }
```

## Dataset flag — be careful

`contribute_to_dataset: true` stores the **full non-system conversation plus model response** server-side and may publish it to a public Hugging Face dataset. It is off unless the caller sends it. There is no PII scrubber. Never enable it with names, credentials, private records, or anything non-public. Documented in `README.md` and `TERMS.md`.

## Environment variables

`PORT` (7860), `GODMODE_API_KEY(S)`, `GODMODE_TIER_KEYS`, `RATE_LIMIT_TOTAL` / `RATE_LIMIT_PER_MINUTE` / `RATE_LIMIT_PER_DAY`, `OPENROUTER_API_KEY`, `HF_TOKEN`, `HF_DATASET_REPO`, `HF_FLUSH_THRESHOLD`, `HF_FLUSH_INTERVAL_MS`. Full table at the end of `API.md`.
