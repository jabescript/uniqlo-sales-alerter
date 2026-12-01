# Deploying the alerter

Two managed options are configured in this repo:

| File | Host | Cost | Notes |
|---|---|---|---|
| `render.yaml` | [Render](https://render.com) | ~$7/mo + $0.25/GB disk | Web UI, git-push deploys, 1:1 with Railway |
| `fly.toml` | [Fly.io](https://fly.io) | ~$2/mo | Cheapest, CLI-driven, same Dockerfile |

Both mount a persistent volume at `/app` so `config.yaml` (written by the settings
UI) and `.seen_variants.json` (new-deal state) survive restarts and redeploys.

## What the app needs

- One always-on process listening on `$PORT` (`/health`, `/settings`).
- Outbound HTTPS to `www.uniqlo.com` (no inbound traffic besides the health check).
- A writable `/app` volume.
- `TZ` set to your local zone — `quiet_hours` uses server local time.
- Secrets: `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` (never commit them).

## Render (recommended)

1. Push this repo to GitHub.
2. Render Dashboard → **New → Blueprint** → select the repo. It reads `render.yaml`.
3. When prompted, fill the two `sync: false` values:
   - `TELEGRAM_BOT_TOKEN`
   - `TELEGRAM_CHAT_ID`
4. Deploy. Check `https://<service>.onrender.com/health` → `{"status":"ok"}`.
5. Open `https://<service>.onrender.com/settings` to verify config took effect.

> The disk is mounted at `/app`, so the first boot creates `/app/config.yaml`
> from the env vars. Later edits via `/settings` persist and are not overwritten
> on redeploy.

## Fly.io (cheapest)

```bash
fly launch --no-deploy          # reuse the existing fly.toml
fly volumes create alerter_data --size 1 --region sin
fly secrets set TELEGRAM_BOT_TOKEN=... TELEGRAM_CHAT_ID=...
fly deploy
fly open /health
```

## Migration checklist

1. Copy the existing state so you don't re-alert everything as "new":
   `scp` or paste the current `.seen_variants.json` content into the volume at
   `/app/data/.seen_variants.json` after the first boot.
2. Run both hosts for one check cycle, then stop the old one.
3. Confirm Telegram delivery, then remove the old deployment.

## Gotchas

- **`PORT`**: Render injects it (10000); the app reads it, so don't hardcode 8000 there.
  On Fly it is fixed at 8000 by `internal_port`.
- **Timezone**: without `TZ`, quiet hours are evaluated in UTC and will be wrong.
- **Bot blocking**: Uniqlo sits behind Cloudflare. If checks start failing from
  the new host, try a different region before changing code.
- **One replica only**: `config.yaml` and state are file-based; don't scale to
  multiple instances.
