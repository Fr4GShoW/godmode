---
name: godmod3-deploy
description: Deploy G0DM0D3 - static hosting of index.html, the Docker self-host stack, Hugging Face Spaces, Cloudflare Pages telemetry, nginx config, and local model backends. Use for hosting, container, reverse-proxy, CORS, or local-inference setup questions about G0DM0D3.
---

# Deploying G0DM0D3

Pick the target based on which surface matters:

## 1. Standalone UI (simplest)

`index.html` is a self-contained vanilla file — no build, no install.

```bash
python3 -m http.server 8000     # or open index.html directly
```

Upload it to any static host (GitHub Pages, Vercel, Netlify, Cloudflare Pages). Repo extras for static hosting: `_headers` (security/cache headers) and `_redirects` (deny `/src/*`, `/.env`, `Dockerfile`, `tsconfig*`, `API.md`).

**Telemetry on a static host:** `POST /api/telemetry` needs the Cloudflare Pages Function `functions/api/telemetry.ts` deployed on the same Pages project, plus Hugging Face variables. Without it the UI works but events go nowhere. Bind a KV namespace `TELEMETRY_KV` (see `wrangler.toml`) or events buffer in isolate memory and flush to HF in batches.

## 2. Full self-host stack (Docker Compose)

```bash
cp .env.example .env     # fill OPENROUTER_API_KEY
docker compose up --build -d
# -> http://localhost:3000
```

- `api` service: `Dockerfile` → Node 20-slim, copies `api/`, `src/lib/`, `src/stm/`, runs `npx tsx api/server.ts` on **7860**, non-root user, healthcheck on `/v1/health`.
- `web` service: `Dockerfile.web` → two-stage Next.js static export served by **nginx** (`nginx.conf` proxies `/api/*` to the backend), published on `${WEB_PORT:-3000}:80`.
- A server-side `OPENROUTER_API_KEY` means friends can use it without their own keys.

## 3. Hugging Face Spaces (API only)

1. Create a Space with the **Docker** SDK.
2. Push `api/`, `src/lib/`, `src/stm/`, `Dockerfile`, `package.json`.
3. Set secrets: `GODMODE_API_KEY` (and optionally `HF_TOKEN`, `HF_DATASET_REPO`).
4. Live at `https://<space>.hf.space/v1/` (HF expects port 7860 — already set in the Dockerfile).

## 4. Local model backends

Any OpenAI-compatible server works (`/v1/models` + `/v1/chat/completions`), restricted to `localhost` / `127.0.0.1` / `::1`:

| Backend | Base URL |
|---|---|
| Ollama | `http://localhost:11434/v1` |
| LM Studio | `http://localhost:1234/v1` |
| llama.cpp / vLLM | your server's `/v1` |

Settings → API Keys → Local Models → **Test & Discover Models**. Multiple comma-separated model IDs race together in ULTRAPLINIAN; Local-only mode uses the **first** model for helper/judge calls, so put the strongest local judge first.

**CORS is the usual failure**: a hosted `https://godmod3.ai` page must be allowed by the local server. Self-host `index.html` locally for a clean local boundary. Full troubleshooting in `LOCAL_MODELS.md`.

## Checklist before shipping

- [ ] Keys are in env vars / `.env` (never committed; `.env` is 404'd by `_redirects`)
- [ ] API auth enabled (`GODMODE_API_KEY`) if the deployment is public — it is **open access** otherwise
- [ ] Tier keys assigned (`GODMODE_TIER_KEYS`) if you expose paid tiers
- [ ] Telemetry: either deploy the Pages Function or tell users about No-Log / Local-only modes (see `godmod3-privacy`)
- [ ] AGPL-3.0: network-facing modifications require offering corresponding source
