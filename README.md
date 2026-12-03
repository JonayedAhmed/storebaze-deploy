# storebaze-deploy

Infrastructure and deployment configuration for the StoreBaze production stack.

This repo holds **only** the orchestration files — the four service images are
built from their own repos:

| Service repo | Image |
|---|---|
| [storebaze-merchant-mt-be](https://github.com/JonayedAhmed/storebaze-merchant-mt-be) | `ghcr.io/jonayedahmed/storebaze-merchant-mt-be` |
| [storebaze-merchant-mt-fe](https://github.com/JonayedAhmed/storebaze-merchant-mt-fe) | `ghcr.io/jonayedahmed/storebaze-merchant-mt-fe` |
| [storebaze-landing](https://github.com/JonayedAhmed/storebaze-landing) | `ghcr.io/jonayedahmed/storebaze-landing` |
| [control-panel](https://github.com/JonayedAhmed/control-panel) | `ghcr.io/jonayedahmed/control-panel` |

## What's in here

| File | Purpose |
|---|---|
| `docker-compose.yml` | Production stack — pulls 4 images, runs them + the `mcp` gateway (the backend image as `node mcp-server.js`, StoreBaze Core) + Caddy |
| `Caddyfile` | Reverse-proxy rules + auto-HTTPS + wildcard tenant cert |
| `caddy/Dockerfile` | Custom Caddy with Cloudflare DNS plugin |
| `envs/*/.env.production.template` | Per-service env templates, incl. `envs/mcp/` (real values live ONLY on the server) |
| `DEPLOYMENT.md` | Full step-by-step deployment guide |

## Quick start

See [DEPLOYMENT.md](DEPLOYMENT.md). Production is deployed **by hand, as
pinned release tags** ([§11](DEPLOYMENT.md#11-manual-deployment--how-production-is-deployed)):
build each changed service from `origin/main` on a laptop (`linux/amd64`), load
the image onto the droplet (`docker save | ssh | docker load`), switch
`IMAGE_TAG` in `/root/.env`, recreate only the changed services (backend before
the frontends; the backend image also runs `mcp`), verify, and keep the previous
release as the rollback. There is no CI pipeline (removed 2026-12-03) and no
`docker compose pull` deploy.

## Branching

- `main` → production
- Changes to compose/env templates → PR → review → merge → SSH + `git pull`
- Caddyfile changes: validate and reload as in [DEPLOYMENT.md §11.11](DEPLOYMENT.md#1111-changing-the-caddyfile-reload-never-restart)
