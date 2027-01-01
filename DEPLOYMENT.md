# StoreBaze Deployment Guide

End-to-end guide for deploying the four StoreBaze services to a single
DigitalOcean droplet using GitHub Container Registry (GHCR), Docker Compose,
and Caddy.

> **Status, 2027-01-01 — production is deployed by hand, as pinned manual
> releases (§11).** Production runs `manual-20270101-0403`; the release before it,
> `manual-20270101-0352`, is kept as the rollback (§11.8; §11 lists every release). The GitHub Actions image workflows were removed
> from the four service repos on 2026-12-03 and the CI-built `:latest` images
> removed from the droplet: the pull-`:latest`-and-restart flow of §4–§5 is
> retired, kept below as a record. To automate again later, see §11.9.

---

## 1. Architecture overview

```
                            Internet
                               │
                       ┌───────▼────────┐
                       │ storebaze-caddy│  :80 / :443
                       │  (auto-HTTPS)  │
                       └───┬───┬───┬─┬──┘
                           │   │   │ │
            ┌──────────────┘   │   │ └──────────────┐
            │                  │   │                │
   storebaze.com           api.storebaze.com   control.        *.storebaze.com
   www.storebaze.com                           storebaze       (wildcard tenants)
            │                  │                .com                  │
            ▼                  ▼                  │                   ▼
     storebaze-landing  storebaze-backend  storebaze-     storebaze-merchant-
       :3000              :5000            control-panel  frontend
                                            :3000          :3000
                            │                                         │
                            ▼                                         │
                       /root/uploads ── shared volume ────────────────┘
                            │
                            ▼
                       MongoDB Atlas (external)
```

| Public host | → Compose service | Container name | Port |
|---|---|---|---|
| `storebaze.com`, `www.storebaze.com` | `landing` | `storebaze-landing` | 3000 |
| `api.storebaze.com` | `backend` | `storebaze-backend` | 5000 |
| `control.storebaze.com` | `control-panel` | `storebaze-control-panel` | 3000 |
| `*.storebaze.com` | `merchant-fe` | `storebaze-merchant-frontend` | 3000 |
| `auth.storebaze.com` (`/oauth/*`, `/.well-known/*` only) | `backend` | `storebaze-backend` | 5000 |
| `mcp.storebaze.com` | `mcp` | `storebaze-mcp` | 5100 |
| (reverse proxy) | `caddy` | `storebaze-caddy` | 80/443 |

Since 2026-12-03 (StoreBaze Core, CORE-004): `auth.storebaze.com` is the
OAuth authorization server AI apps connect through — served by the backend,
which answers its OAuth routes only at that host; the consent page itself is
`storebaze.com/connect/*` on the landing. `mcp.storebaze.com` is the MCP
gateway (connector URL `https://mcp.storebaze.com/mcp`): the backend image
run as `node mcp-server.js` in its own `mcp` container, with its own env file
holding only the database and public URLs.

---

## 2. The 4 GitHub repos and the deploy repo

| Repo | Image | Build |
|---|---|---|
| [storebaze-merchant-mt-be](https://github.com/JonayedAhmed/storebaze-merchant-mt-be) | `ghcr.io/jonayedahmed/storebaze-merchant-mt-be` | by hand, §11.4 (workflow removed 2026-12-03) |
| [storebaze-merchant-mt-fe](https://github.com/JonayedAhmed/storebaze-merchant-mt-fe) | `ghcr.io/jonayedahmed/storebaze-merchant-mt-fe` | by hand, §11.4 (workflow removed 2026-12-03) |
| [storebaze-landing](https://github.com/JonayedAhmed/storebaze-landing) | `ghcr.io/jonayedahmed/storebaze-landing` | by hand, §11.4 (workflow removed 2026-12-03) |
| [control-panel](https://github.com/JonayedAhmed/control-panel) | `ghcr.io/jonayedahmed/control-panel` | by hand, §11.4 (workflow removed 2026-12-03) |
| **storebaze-deploy** (this repo) | — (orchestration only) | n/a |

Release images are built from `origin/main` of each service repo on a laptop
and loaded onto the droplet (§11); nothing is built on push. The backend image
also runs the `mcp` service. The deploy repo holds the compose file, the
Caddyfile and the env templates.

---

## 3. One-time setup

### 3.1 GitHub Actions variables / secrets (per service repo)

> **Not used since 2026-12-03** — the workflows were removed. The build values
> now come from the droplet's env files (§11.4). Kept as a record.

Open each repo → Settings → Secrets and variables → Actions.

**storebaze-merchant-mt-fe** — needed because the FE bundle bakes these in:

| Type | Name | Value |
|---|---|---|
| Variable | `NEXT_PUBLIC_BASE_URL` | `https://api.storebaze.com` |
| Variable | `NEXT_PUBLIC_PLATFORM_DOMAIN` | `storebaze.com` |
| Variable | `NEXT_PUBLIC_LANDING_PORT` | *(leave empty)* |
| Secret | `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` | `pk_live_...` |

**storebaze-landing**:

| Type | Name | Value |
|---|---|---|
| Variable | `NEXT_PUBLIC_API_URL` | `https://api.storebaze.com/api` |
| Variable | `NEXT_PUBLIC_STOREFRONT_BASE` | `https://storebaze.com` |
| Variable | `NEXT_PUBLIC_PLATFORM_DOMAIN` | `storebaze.com` |

**control-panel**:

| Type | Name | Value |
|---|---|---|
| Variable | `NEXT_PUBLIC_BASE_URL` | `https://api.storebaze.com` |
| Variable | `NEXT_PUBLIC_PLATFORM_NAME` | `StoreBaze` |

**storebaze-merchant-mt-be** — none needed (env values come from server-side
`.env.production`, not baked).

### 3.2 DigitalOcean droplet

Recommended: `s-2vcpu-4gb` ($24/mo, comfortable headroom for 5 Node procs +
Caddy + cron jobs). Ubuntu 24.04 LTS. SSH key pre-loaded.

After it boots, get the public IPv4 address — it goes into your DNS records
next.

### 3.3 DNS records (Cloudflare)

Pointing all of these at the droplet's IP:

| Type | Name | Value | Proxy |
|---|---|---|---|
| A | `@` (storebaze.com) | `<droplet-ip>` | DNS only (grey cloud) |
| A | `www` | `<droplet-ip>` | DNS only |
| A | `api` | `<droplet-ip>` | DNS only |
| A | `control` | `<droplet-ip>` | DNS only |
| A | `auth` | `<droplet-ip>` | DNS only — StoreBaze Core (2026-12-03) |
| A | `mcp` | `<droplet-ip>` | DNS only — StoreBaze Core (2026-12-03) |
| A | `*` | `<droplet-ip>` | DNS only |
| A | `ingress` | `<droplet-ip>` | DNS only (used as the CNAME target merchants point their custom domains at — see §5.7) |

> Keep Cloudflare proxy **OFF** (DNS only) initially. Caddy handles HTTPS
> end-to-end. You can re-enable the orange cloud later for DDoS protection
> with full-strict mode if desired. The `ingress` record must stay DNS only
> so merchant DNS resolves directly to the droplet (HTTP-01 challenges and
> SNI both depend on this).
>
> `api`, `auth` and `mcp` must stay **DNS only** and need their own records
> (a proxied `*` record would otherwise answer for them): the backend and the
> MCP gateway trust exactly one proxy hop, Caddy (`TRUST_PROXY_HOPS=1`), for
> client addresses and rate limits. Do not proxy them or change the hop count
> as a shortcut. Caddy serves `auth.` and `mcp.` with the `*.storebaze.com`
> wildcard certificate, like `api.` and `control.`.

### 3.4 Cloudflare API token

Needed for the `*.storebaze.com` wildcard cert (DNS-01 challenge).

Dashboard → My Profile → API Tokens → Create Token → custom template:

- Permissions: `Zone → Zone → Read`, `Zone → DNS → Edit`
- Zone Resources: Include → Specific zone → `storebaze.com`
- TTL: no expiry (or rotate yearly)

Copy the token — you'll put it in `/root/.env` on the droplet shortly.

### 3.5 Droplet bootstrap

SSH into the droplet as `root`:

```bash
# Docker
curl -fsSL https://get.docker.com | sh
docker --version       # sanity check

# Folder layout
mkdir -p /root/envs/storebaze-merchant-mt-be \
         /root/envs/storebaze-merchant-mt-fe \
         /root/envs/storebaze-landing \
         /root/envs/control-panel \
         /root/uploads

# Clone the deploy repo
git clone https://github.com/JonayedAhmed/storebaze-deploy.git /root/storebaze-deploy
```

### 3.6 Server-side env files

```bash
cd /root/storebaze-deploy

# Copy templates into the runtime locations (one-time)
cp envs/storebaze-merchant-mt-be/.env.production.template  /root/envs/storebaze-merchant-mt-be/.env.production
cp envs/storebaze-merchant-mt-fe/.env.production.template  /root/envs/storebaze-merchant-mt-fe/.env.production
cp envs/storebaze-landing/.env.production.template         /root/envs/storebaze-landing/.env.production
cp envs/control-panel/.env.production.template             /root/envs/control-panel/.env.production
mkdir -p /root/envs/mcp
cp envs/mcp/.env.production.template                       /root/envs/mcp/.env.production   # StoreBaze Core MCP gateway

# Lock them down (root-only readable)
chmod 600 /root/envs/*/.env.production

# Fill in real values
nano /root/envs/storebaze-merchant-mt-be/.env.production
nano /root/envs/storebaze-merchant-mt-fe/.env.production
nano /root/envs/storebaze-landing/.env.production
nano /root/envs/control-panel/.env.production
nano /root/envs/mcp/.env.production    # MONGODB_URI, STORE_BASE_DOMAIN, EVENT_LOG_TTL_DAYS = the backend's own values
```

### 3.7 Compose-level env (`/root/.env`)

```bash
cat > /root/.env <<'EOF'
GHCR_OWNER=jonayedahmed
IMAGE_TAG=latest
CLOUDFLARE_API_TOKEN=cf_replace_me
EOF
chmod 600 /root/.env
```

Then symlink it so compose finds it next to the compose file:

```bash
ln -sf /root/.env /root/storebaze-deploy/.env
```

### 3.8 GHCR login on the droplet

Private packages need auth. Create a GitHub Personal Access Token (classic)
with **only** the `read:packages` scope at
[github.com/settings/tokens](https://github.com/settings/tokens).

```bash
# On the droplet — paste the PAT when prompted
echo "<your-PAT>" | docker login ghcr.io -u JonayedAhmed --password-stdin
```

This is one-time per droplet.

### 3.9 (Optional but recommended) `update.sh` helper

```bash
cat > /root/update.sh <<'EOF'
#!/usr/bin/env bash
set -euo pipefail
cd /root/storebaze-deploy
git pull --ff-only
docker compose pull
docker compose up -d
docker image prune -f
docker compose ps
EOF
chmod +x /root/update.sh
```

Now any future deploy is just `ssh root@droplet /root/update.sh`.

---

## 4. First deploy

Once the 4 service workflows have run at least once and the images exist on
GHCR:

```bash
cd /root/storebaze-deploy
docker compose build caddy      # builds the local Caddy image with DNS plugin
docker compose pull             # fetches the 4 GHCR images
docker compose up -d            # starts everything

docker compose ps               # all containers should be "Up (healthy)"
docker compose logs -f caddy    # watch cert issuance
```

Caddy will request:

- HTTP-01 certs for `storebaze.com`, `www.`, `api.`, `control.` — takes ~30s
  per host
- DNS-01 cert for `*.storebaze.com` (via Cloudflare token) — takes ~1 min

If you see `obtained certificate` in the Caddy logs, you're live. Visit
[https://storebaze.com](https://storebaze.com) to confirm.

---

## 5. The update flow (the whole point)

> **Retired 2026-12-03** — the workflows that built `:latest` were removed, and
> `git pull` on the droplet can detach Caddy's bind-mounted Caddyfile (§11.11).
> Deploy with §11. Kept as a record of the original design.

### 5.1 Code change to a service

```bash
# Your laptop
git push origin main    # in storebaze-merchant-mt-be (for example)
```

GitHub Actions builds the new image and pushes
`ghcr.io/jonayedahmed/storebaze-merchant-mt-be:latest` + `:<git-sha>`.

```bash
# Droplet — one command
ssh root@droplet /root/update.sh
```

### 5.2 Pinning a specific commit

```bash
# /root/.env
IMAGE_TAG=abc1234     # any git SHA from any of the 4 repos
```

```bash
ssh root@droplet /root/update.sh
```

> **Note**: `IMAGE_TAG` is shared across all 4 services. Mix-and-match per
> service isn't supported by this compose file (keeps things simple).
> When you need to roll back **one** service to an older sha, hard-code its
> `image:` tag temporarily.

### 5.3 Rollback

```bash
docker images | grep storebaze     # find the previous sha
sed -i 's/^IMAGE_TAG=.*/IMAGE_TAG=<previous-sha>/' /root/.env
/root/update.sh
```

### 5.4 Updating just one service

```bash
ssh root@droplet
cd /root/storebaze-deploy
docker compose pull merchant-fe
docker compose up -d merchant-fe
```

### 5.5 Changing env values

```bash
nano /root/envs/storebaze-merchant-mt-be/.env.production
docker compose up -d backend       # recreate with new env
```

> `NEXT_PUBLIC_*` changes require a rebuild, not just a restart. Update the
> matching **GitHub Actions Variable** in the service repo, then re-run the
> workflow, then `update.sh` on the droplet.

### 5.6 Infra changes (compose / Caddy / templates)

```bash
# Laptop
git push origin main      # in storebaze-deploy
# Droplet
ssh root@droplet "cd /root/storebaze-deploy && git pull && docker compose up -d"
```

### 5.7 Custom merchant domains (Phase 8 — `on_demand_tls`)

Phase 8 lets a Pro/Enterprise merchant serve their storefront at their own
domain (e.g. `yourbrand.com`). Caddy issues the cert on demand via HTTP-01,
gated by the backend ask endpoint `/api/public/domain-allowed`.

**One-time setup** (only required the first time Phase 8 ships to a droplet):

1. Confirm the `ingress.storebaze.com` A record from §3.3 exists and points
   at the droplet IP (DNS only / grey cloud).
2. Confirm port 80 is open in the droplet firewall (already required for
   the existing HTTP→HTTPS redirects; HTTP-01 reuses it).
3. Pull the updated `Caddyfile` and reload Caddy in place — no image rebuild
   needed, the Caddyfile is bind-mounted:

   ```bash
   ssh root@droplet
   cd /root/storebaze-deploy
   git pull
   docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile
   docker compose logs --tail 50 caddy   # confirm no parse errors
   ```

   If `caddy reload` fails (rare — only on Caddyfile syntax errors), fall
   back to `docker compose restart caddy`.

**Smoke test** with a throwaway domain:

1. In Cloudflare/registrar for a test domain, add a CNAME:
   `@ → ingress.storebaze.com` (or A → `<droplet-ip>` if your DNS host
   can't flatten CNAMEs at apex).
2. As a merchant on a Pro/Enterprise plan, go to `/admin/settings/domain`,
   add the domain, verify the ownership TXT.
3. Hit `https://<test-domain>` — first request takes ~5–10 s while Caddy
   completes the HTTP-01 challenge. Subsequent requests are instant.
4. Backend log should show `GET /api/public/domain-allowed?domain=...` → 200.
   Caddy log should show `obtained certificate` once.

**Rollback** (disable the Phase 8 branch without reverting the FE/BE):

Comment out the `:443 { ... on_demand ... }` block at the bottom of
`Caddyfile`, `git push`, and re-run the reload step above. Existing
storebaze.com hosts and `*.storebaze.com` are unaffected.

> Issued merchant certs persist in the `caddy_data` named volume — they're
> auto-renewed (~60 days in) as long as the domain still resolves to us and
> the ask endpoint still returns 200. If a merchant removes their domain,
> the cert sits idle until expiry; harmless.

---

## 6. Day-2 operations

### Logs
```bash
docker compose logs -f --tail=200 backend
docker compose logs -f --tail=200 merchant-fe
docker compose logs -f --tail=200 caddy
```

### Status
```bash
docker compose ps
```

### Shell into a container
```bash
docker compose exec backend sh
docker compose exec merchant-fe sh
```

### Restart one service
```bash
docker compose restart backend
```

### Resource usage
```bash
docker stats --no-stream
docker system df
```

### Cleanup
```bash
docker image prune -f                  # remove dangling images
docker system prune -af --volumes      # nuclear — frees most space
```

> Do **not** run the second command or `docker image prune -a`: they delete
> every image no container is running — including the previous release kept
> as the rollback — and `--volumes` would take Caddy's certificates. Clean up
> by name instead (§11.8).

---

## 7. Backups

| What | Where | How |
|---|---|---|
| MongoDB | Atlas | Enable Atlas automated daily snapshots (free on M0 → paid plans) |
| Uploads | `/root/uploads` | `rsync -avz /root/uploads/ backup-host:/storebaze-uploads/` daily |
| Caddy certs | `caddy_data` named volume | Optional — Caddy auto re-issues on first boot if lost |
| Env files | `/root/envs/`, `/root/.env` | Keep a copy in a password manager / encrypted note |

DigitalOcean weekly droplet backups ($1.20/mo on a $24 droplet) cover all
of the above in one go — recommended.

---

## 8. Cost summary

| Item | Cost / month |
|---|---|
| Droplet (`s-2vcpu-4gb`) | $24 |
| MongoDB Atlas M0 | $0 |
| GHCR (4 private images) | $0 |
| GitHub Actions (free tier ~2000 min on private repos) | $0 |
| Caddy + Let's Encrypt | $0 |
| Cloudflare DNS + token | $0 |
| DO backups (recommended) | ~$5 |
| **Total** | **~$29** |

---

## 9. Troubleshooting

**`docker compose pull` says "denied"**
→ The droplet isn't logged into GHCR. Re-run §3.8 with a fresh PAT
that has `read:packages`.

**Caddy can't get a cert for `*.storebaze.com`**
→ `docker compose logs caddy` will show the ACME error.
  Check `CLOUDFLARE_API_TOKEN` is set in `/root/.env` and that the token
  has Zone:DNS:Edit on the `storebaze.com` zone.

**`docker compose config` warns about variables**
→ `/root/.env` isn't being read. Confirm `ln -sf /root/.env /root/storebaze-deploy/.env`
  in §3.7 was done, or run compose with `--env-file /root/.env`.

**Tenant subdomain shows the wrong store**
→ `NEXT_PUBLIC_PLATFORM_DOMAIN` must be `storebaze.com` AND that value must
  have been set as a GitHub Actions **Variable** in storebaze-merchant-mt-fe
  before the image was built. Re-run the workflow if not.

**Backend logs `MongoServerSelectionError`**
→ MongoDB Atlas IP allowlist doesn't include the droplet. Add the droplet IP
  in Atlas → Network Access.

**Uploads disappear after deploy**
→ The volume in compose must be `/root/uploads:/uploads`. Verify with
  `docker compose config | grep -A1 uploads`.

**Stripe webhooks 400 with "signature invalid"**
→ The webhook URL on Stripe must be `https://api.storebaze.com/api/webhooks/...`
  AND the matching secret in `/root/envs/storebaze-merchant-mt-be/.env.production`
  must be that destination's signing secret, from the **same Stripe mode as
  `STRIPE_SECRET_KEY`** (sandbox before launch, live after) — two destinations,
  two secrets: `stripe-connect` ("events from connected accounts") →
  `STRIPE_CONNECT_WEBHOOK_SECRET`, `stripe-platform` ("events on your account")
  → `STRIPE_PLATFORM_WEBHOOK_SECRET`. Recreate the backend after changing them.
  The event lists are in the docs repo, `features/STRIPE-DIRECT-CHARGES.md` §7.
  Stripe reporting "could not connect" instead means the destination's URL is
  wrong (Stripe never reached the server).

**Custom merchant domain stuck without HTTPS (Phase 8)**
→ Tail `docker compose logs -f caddy` while hitting the domain. Common causes:
  1. Backend ask endpoint returning 404 — the domain isn't `customDomainStatus='verified'`
     yet, or the merchant's plan lost the `customDomain` feature flag.
     Hit `https://api.storebaze.com/api/public/domain-allowed?domain=<host>`
     directly to confirm.
  2. Merchant's DNS not pointing at `ingress.storebaze.com` (or the droplet IP).
     `dig +short <host>` should resolve to the droplet IP.
  3. Port 80 blocked at the droplet firewall — HTTP-01 can't complete.
     `curl -I http://<host>/.well-known/acme-challenge/test` should hit Caddy.

---

## 10. Quick reference

```bash
# Where things live on the droplet
/root/storebaze-deploy/        # cloned deploy repo (this one)
/root/envs/<service>/.env.production
/root/uploads/                 # persistent
/root/.env                     # GHCR_OWNER, IMAGE_TAG, CLOUDFLARE_API_TOKEN

# Most common commands
# deploy: §11 (manual release — build on the laptop, load, switch IMAGE_TAG)
docker compose ps              # health check
docker compose logs -f <svc>   # tail logs
docker compose restart <svc>   # bounce one service

# Service / container names
#   service          container
#   backend          storebaze-backend
#   merchant-fe      storebaze-merchant-frontend
#   landing          storebaze-landing
#   control-panel    storebaze-control-panel
#   mcp              storebaze-mcp            (backend image, node mcp-server.js)
#   caddy            storebaze-caddy
```

---

## 11. Manual deployment — how production is deployed

> Began 2026-10-09 as a fallback while GitHub Actions was billing-locked; since
> 2026-12-03 it is **the** deployment method — the workflows were removed and
> the CI `:latest` images with them (§11.9 for automating again).

**Status.** In use; 78 releases so far, all end to end as written here,
with no rollback.

| Release | Date | backend | merchant-fe | landing | control-panel |
|---|---|---|---|---|---|
| `manual-20261009-2050` | 2026-10-09 | `9809022` | `74d61b9` | `b1ee5e7` | `d723576` (CI image) |
| `manual-20261009-2155` | 2026-10-09 | `dd23971` | `5b72d24` | `6ca2f51` | `d723576` (CI image) |
| `manual-20261010-0008` | 2026-10-10 | `3e6b4a0` | `d9cb12c` | `6ca2f51` (not rebuilt) | `d723576` (CI image) |
| `manual-20261010-0320` | 2026-10-10 | `106153b` | `8f091df` | `6ca2f51` (not rebuilt) | `d723576` (CI image) |
| `manual-20261014-1449` | 2026-10-14 | `669731c` | `b1ebece` | `6ca2f51` (not rebuilt) | `d723576` (CI image) |
| `manual-20261021-0809` | 2026-10-21 | `b2b8327` | `cf5345a` | `1e02895` | `d723576` (CI image) |
| `manual-20261021-0857` | 2026-10-21 | `b2b8327` (not rebuilt) | `cf5345a` (not rebuilt) | `ecd8236` | `d723576` (CI image) |
| `manual-20261029-2105` | 2026-10-29 | `f911a94` | `e1d05f0` | `7a17b69` | `18256ad` |
| `manual-20261030-0206` | 2026-10-30 | `f911a94` (not rebuilt) | `9f215e2` | `0a521bc` | `5720f82` |
| `manual-20261030-0635` | 2026-10-30 | `4a5753a` | `de5bb61` | `0a521bc` (not rebuilt) | `5720f82` (not rebuilt) |
| `manual-20261030-0650` | 2026-10-30 | `4a5753a` (not rebuilt) | `de5bb61` (not rebuilt) | `37deb89` | `5720f82` (not rebuilt) |
| `manual-20261030-1824` | 2026-10-30 | `7886c5b` | `de5bb61` (not rebuilt) | `2428e0a` | `5720f82` (not rebuilt) |
| `manual-20261030-1902` | 2026-10-30 | `7886c5b` (not rebuilt) | `de5bb61` (not rebuilt) | `67f2612` | `5720f82` (not rebuilt) |
| `manual-20261030-1936` | 2026-10-30 | `7886c5b` (not rebuilt) | `c8ec01c` | `4339aa2` | `e7c2ee7` |
| `manual-20261031-0306` | 2026-10-31 | `7886c5b` (not rebuilt) | `c8ec01c` (not rebuilt) | `1d82190` | `e7c2ee7` (not rebuilt) |
| `manual-20261105-0831` | 2026-11-05 | `7886c5b` (not rebuilt) | `c8ec01c` (not rebuilt) | `4c91b02` | `e7c2ee7` (not rebuilt) |
| `manual-20261105-0842` | 2026-11-05 | `7886c5b` (not rebuilt) | `c8ec01c` (not rebuilt) | `5850cae` | `e7c2ee7` (not rebuilt) |
| `manual-20261106-2234` | 2026-11-06 | `7886c5b` (not rebuilt) | `5bdd076` | `5850cae` (not rebuilt) | `e7c2ee7` (not rebuilt) |
| `manual-20261108-0725` | 2026-11-08 | `c340238` | `ac4ac98` | `5850cae` (not rebuilt) | `e7c2ee7` (not rebuilt) |
| `manual-20261108-1725` | 2026-11-08 | `3a5c700` | `ac4ac98` (not rebuilt) | `5850cae` (not rebuilt) | `e7c2ee7` (not rebuilt) |
| `manual-20261113-0957` | 2026-11-13 | `3a5c700` (not rebuilt) | `5440b25` | `5850cae` (not rebuilt) | `e7c2ee7` (not rebuilt) |
| `manual-20261117-1707` | 2026-11-17 | `9045c94` | `4046aa5` | `5850cae` (not rebuilt) | `e7c2ee7` (not rebuilt) |
| `manual-20261122-1608` | 2026-11-22 | `9045c94` (not rebuilt) | `13d5d5b` | `5850cae` (not rebuilt) | `e7c2ee7` (not rebuilt) |
| `manual-20261122-1617` | 2026-11-22 | `9045c94` (not rebuilt) | `a5aac5a` | `5850cae` (not rebuilt) | `e7c2ee7` (not rebuilt) |
| `manual-20261122-1732` | 2026-11-22 | `467608c` | `27b05c5` | `5850cae` (not rebuilt) | `e7c2ee7` (not rebuilt) |
| `manual-20261122-1810` | 2026-11-22 | `467608c` (not rebuilt) | `106afa0` | `5850cae` (not rebuilt) | `e7c2ee7` (not rebuilt) |
| `manual-20261122-1817` | 2026-11-22 | `592ac7a` | `869b9fb` | `5850cae` (not rebuilt) | `e7c2ee7` (not rebuilt) |
| `manual-20261127-0225` | 2026-11-27 | `592ac7a` (not rebuilt) | `e9f5e9d` | `4554e67` | `e7c2ee7` (not rebuilt) |
| `manual-20261127-2030` | 2026-11-27 | `592ac7a` (not rebuilt) | `e9f5e9d` (not rebuilt) | `4554e67` (not rebuilt) | `9317e93` |
| `manual-20261203-0905` | 2026-12-03 | `e7366f4` (also runs `mcp`) | `4d1172c` | `35a29ab` | `f479045` |
| `manual-20261203-1838` | 2026-12-03 | `8391174` (also runs `mcp`) | `4d1172c` (not rebuilt) | `35a29ab` (not rebuilt) | `181cf5a` |
| `manual-20261203-1904` | 2026-12-03 | `87da2db` (also runs `mcp`) | `4d1172c` (not rebuilt) | `35a29ab` (not rebuilt) | `181cf5a` (not rebuilt) |
| `manual-20261203-2253` | 2026-12-03 | `87da2db` (not rebuilt) | `4d1172c` (not rebuilt) | `b37cbce` | `181cf5a` (not rebuilt) |
| `manual-20261203-2302` | 2026-12-03 | `87da2db` (not rebuilt) | `2a60da9` | `f6bef51` | `b743ab2` |
| `manual-20261204-0019` | 2026-12-04 | `87da2db` (not rebuilt) | `fb10136` | `f6bef51` (not rebuilt) | `b743ab2` (not rebuilt) |
| `manual-20261204-0104` | 2026-12-04 | `80f8a31` (also runs `mcp`) | `fb10136` (not rebuilt) | `3c0f20a` | `b743ab2` (not rebuilt) |
| `manual-20261204-0623` | 2026-12-04 | `e3c7bfe` (also runs `mcp`) | `fb10136` (not rebuilt) | `a9625da` | `b743ab2` (not rebuilt) |
| `manual-20261204-1606` | 2026-12-04 | `e3c7bfe` (not rebuilt; recreated for its env) | `fb10136` (rebuilt: build value changed) | `a9625da` (not rebuilt) | `b743ab2` (not rebuilt) |
| `manual-20261204-1621` | 2026-12-04 | `e3c7bfe` (not rebuilt) | `fb10136` (not rebuilt) | `2312069` | `b743ab2` (not rebuilt) |
| `manual-20261204-1846` | 2026-12-04 | `e3c7bfe` (not rebuilt) | `fb10136` (not rebuilt) | `bb154c1` | `b743ab2` (not rebuilt) |
| `manual-20261204-1855` | 2026-12-04 | `e3c7bfe` (not rebuilt) | `fb10136` (not rebuilt) | `0e5cf04` | `b743ab2` (not rebuilt) |
| `manual-20261204-1900` | 2026-12-04 | `e3c7bfe` (not rebuilt) | `fb10136` (not rebuilt) | `049bd2b` | `b743ab2` (not rebuilt) |
| `manual-20261205-0554` | 2026-12-05 | `e3c7bfe` (not rebuilt) | `fb10136` (not rebuilt) | `b7936f0` | `b743ab2` (not rebuilt) |
| `manual-20261212-0550` | 2026-12-12 | `6519192` (also runs `mcp`) | `2f3f4c4` | `b7936f0` (not rebuilt; `e09130e` changes a comment only) | `b743ab2` (not rebuilt) |
| `manual-20261213-0517` | 2026-12-13 | `af39460` (also runs `mcp`) | `2d96d4e` | `b7936f0` (not rebuilt) | `b743ab2` (not rebuilt) |
| `manual-20261216-0357` | 2026-12-16 | `8e85b85` (also runs `mcp`) | `b9edd80` | `b7936f0` (not rebuilt) | `b743ab2` (not rebuilt) |
| `manual-20261217-0230` | 2026-12-17 | `c1a9df7` (also runs `mcp`) | `d688f7b` | `b7936f0` (not rebuilt) | `b743ab2` (not rebuilt) |
| `manual-20261217-0818` | 2026-12-17 | `11a68c9` (also runs `mcp`) | `7687c84` | `b7936f0` (not rebuilt) | `b743ab2` (not rebuilt) |
| `manual-20261217-2036` | 2026-12-17 | `14e5834` (also runs `mcp`) | `1c94a2d` | `b7936f0` (not rebuilt) | `b743ab2` (not rebuilt) |
| `manual-20261217-2234` | 2026-12-17 | `3de9821` (also runs `mcp`) | `1c94a2d` (not rebuilt) | `b7936f0` (not rebuilt) | `b743ab2` (not rebuilt) |
| `manual-20261217-2316` | 2026-12-17 | `e8810d6` (also runs `mcp`) | `1c94a2d` (not rebuilt) | `c38d0f7` | `b743ab2` (not rebuilt) |
| `manual-20261218-0314` | 2026-12-18 | `08a24db` (also runs `mcp`) | `930306a` | `c38d0f7` (not rebuilt) | `b743ab2` (not rebuilt) |
| `manual-20261218-0408` | 2026-12-18 | `08a24db` (not rebuilt) | `b4dc6a1` | `c38d0f7` (not rebuilt) | `b743ab2` (not rebuilt) |
| `manual-20261218-0520` | 2026-12-18 | `57bff2b` (also runs `mcp`) | `b62fe82` | `c38d0f7` (not rebuilt) | `b743ab2` (not rebuilt) |
| `manual-20261218-0859` | 2026-12-18 | `83a504a` (also runs `mcp`) | `a892095` | `0656538` | `6d63abc` |
| `manual-20261218-0919` | 2026-12-18 | `1ae398b` (also runs `mcp`) | `0d3b16f` | `f416883` | `6d63abc` (not rebuilt) |
| `manual-20261219-0350` | 2026-12-19 | `590dde5` (also runs `mcp`) | `7812f45` | `f416883` (not rebuilt) | `6d63abc` (not rebuilt) |
| `manual-20261224-0718` | 2026-12-24 | `58f59ed` (also runs `mcp`) | `87c6652` | `f416883` (not rebuilt) | `6d63abc` (not rebuilt) |
| `manual-20261224-1945` | 2026-12-24 | `7c9ca9e` (also runs `mcp`) | `e601396` | `c0c4760` | `6d63abc` (not rebuilt) |
| `manual-20261224-2319` | 2026-12-24 | `280aef1` (also runs `mcp`) | `4da03f8` | `65ef657` | `6d63abc` (not rebuilt) |
| `manual-20261224-2326` | 2026-12-24 | `4e8808a` (also runs `mcp`) | `4da03f8` (not rebuilt) | `65ef657` (not rebuilt) | `6d63abc` (not rebuilt) |
| `manual-20261225-0121` | 2026-12-25 | `1a12016` (also runs `mcp`) | `4da03f8` (not rebuilt) | `1358134` | `6d63abc` (not rebuilt) |
| `manual-20261225-0310` | 2026-12-25 | `673dd76` (also runs `mcp`) | `4da03f8` (not rebuilt) | `6277425` | `6d63abc` (not rebuilt) |
| `manual-20261225-0353` | 2026-12-25 | `673dd76` (not rebuilt; also runs `mcp`) | `4da03f8` (not rebuilt) | `ae49e90` | `6d63abc` (not rebuilt) |
| `manual-20261225-0523` | 2026-12-25 | `a4dc0ad` (also runs `mcp`) | `4da03f8` (not rebuilt) | `ae49e90` (not rebuilt) | `6d63abc` (not rebuilt) |
| `manual-20261226-0041` | 2026-12-26 | `d954419` (also runs `mcp`) | `9d1585e` | `54ba657` | `6f3bf23` |
| `manual-20261226-0056` | 2026-12-26 | `d954419` (not rebuilt; also runs `mcp`) | `9d1585e` (not rebuilt) | `786a5cf` | `6f3bf23` (not rebuilt) |
| `manual-20261226-0113` | 2026-12-26 | `d954419` (not rebuilt; also runs `mcp`) | `55602f2` | `786a5cf` (not rebuilt) | `6f3bf23` (not rebuilt) |
| `manual-20261226-0340` | 2026-12-26 | `d954419` (not rebuilt; also runs `mcp`) | `55602f2` (not rebuilt) | `fa62e0a` | `6f3bf23` (not rebuilt) |
| `manual-20261226-0759` | 2026-12-26 | `d954419` (not rebuilt; also runs `mcp`) | `55602f2` (not rebuilt) | `c74c64b` | `6f3bf23` (not rebuilt) |
| `manual-20261229-0105` | 2026-12-29 | `3d9e325` (also runs `mcp`) | `322cc7f` | `65b3ba0` | `6f3bf23` (not rebuilt) |
| `manual-20261229-0140` | 2026-12-29 | `7857005` (also runs `mcp`) | `322cc7f` (not rebuilt) | `9fdb229` | `6f3bf23` (not rebuilt) |
| `manual-20261231-2242` | 2026-12-31 | `5577409` (also runs `mcp`) | `7f5ce4b` | `f6fc265` | `482a4a2` |
| `manual-20270101-0100` | 2027-01-01 | `9105af5` (also runs `mcp`) | `b6e5305` | `0d8bb9a` | `482a4a2` (not rebuilt) |
| `manual-20270101-0113` | 2027-01-01 | `9105af5` (not rebuilt; also runs `mcp`) | `b6e5305` (not rebuilt) | `d26125e` | `482a4a2` (not rebuilt) |
| `manual-20270101-0231` | 2027-01-01 | `a2e549c` (also runs `mcp`) | `b6e5305` (not rebuilt) | `d26125e` (not rebuilt) | `482a4a2` (not rebuilt) |
| `manual-20270101-0254` | 2027-01-01 | `f4b5b63` (also runs `mcp`) | `b6e5305` (not rebuilt) | `d26125e` (not rebuilt) | `482a4a2` (not rebuilt) |
| `manual-20270101-0344` | 2027-01-01 | `32ecec6` (also runs `mcp`) | `b6e5305` (not rebuilt) | `d26125e` (not rebuilt) | `482a4a2` (not rebuilt) |
| `manual-20270101-0352` | 2027-01-01 | `88ad51d` (also runs `mcp`) | `b6e5305` (not rebuilt) | `d26125e` (not rebuilt) | `482a4a2` (not rebuilt) |
| `manual-20270101-0403` | 2027-01-01 | `88ad51d` (not rebuilt; also runs `mcp`) | `ce6464e` | `f0ece28` | `482a4a2` (not rebuilt) |

**Production runs `IMAGE_TAG=manual-20270101-0403`** (2027-01-01, switched 04:06 UTC, the evening
of 2026-12-31 in Toronto; the owner's instruction). Wording only: the landing site and the admin's
Billing page describe each plan's storefront designs without counts or design names.
- Only `landing` and `merchant-fe` were recreated; both answered again after about 13 seconds. The
  backend, `mcp` and the control panel kept running, under the new tag as well.

**Before it, `manual-20270101-0352`** (2027-01-01, switched 03:53 UTC, the evening
of 2026-12-31 in Toronto; the owner's instruction). The same for the T-shirt of `demo-heavyform`:
its picture under a mouse is back, and bone is its first colour again.
- Done and checked as `0254`, below. The API was away for about 13 seconds. Only `demo-heavyform`
  changed.

**Before that, `manual-20270101-0344`** (2027-01-01, switched 03:44 UTC, the evening
of 2026-12-31 in Toronto; the owner's instruction). One picture of `demo-heavyform` is back: the
one a mouse brings up over the hoodie in the shop.
- Done and checked as `0254`, below. The API was away for about 16 seconds. Only `demo-heavyform`
  changed. No picture had to be deleted.

**Before that, `manual-20270101-0254`** (2027-01-01, switched 03:35 UTC, the evening
of 2026-12-31 in Toronto; the owner's instruction). The same two products of `demo-heavyform`
again: one wall for each product, one more colour of the hoodie, new colours of the T-shirt.
- Backend rebuilt; it and `mcp` recreated, the API away for about 13 seconds. The other three
  alias-tagged from `0231` after the same check, not recreated. Caddy untouched, no env change,
  no migration.
- At its start the backend made that one demo store again; the other three were up to date.
- A fingerprint of every store's settings, pages, products, categories, articles, orders and codes,
  and of every uploaded file, was taken before and after: only `demo-heavyform` changed.
- After: every page of that store, both products in every colour on a computer and a phone, the hosts
  of §11.7; no error lines. Ten pictures that no document names any more were deleted from its uploads.

**Before that, `manual-20270101-0231`** (2027-01-01, switched 02:32 UTC, the evening
of 2026-12-31 in Toronto; the owner's instruction). Seven new pictures for two products of the
demo store `demo-heavyform`: a wall of its own for each colour.
- Backend rebuilt; it and `mcp` recreated, the API away for about 13 seconds. The other three
  alias-tagged from `0113` after checking each container runs that exact image, not recreated.
  Caddy untouched, no env change, no migration.
- At its start the backend made that one demo store again (checked before: nobody had edited it by
  hand); the other three were up to date. Same products, ids and settings as before.
- After: both products in every colour and picture on a computer and a phone; the hosts of §11.7; no
  error lines. The two pictures nothing names any more were deleted from the uploads.

**Before that, `manual-20270101-0113`** (2027-01-01, switched 01:14 UTC, the evening
of 2026-12-31 in Toronto; the owner's approval). One sentence in the Terms, §5.7: what a page
shows after a downgrade when its design came with Scale.
- Landing rebuilt and recreated (about 2 seconds). The other three alias-tagged from `0100`
  after checking each container runs that exact image, not recreated. Caddy untouched, no env
  change, no migration. The Terms version stays `2026-12-31`, so the backend is unchanged.
- After: 18 landing pages on a computer and a phone, the sentence on both; the hosts of §11.7;
  every store answers; no error lines. Every uploaded picture is in use; none removed.

**Before that, `manual-20270101-0100`** (2027-01-01, switched 01:04 UTC, which was
the evening of 2026-12-31 in Toronto; the owner's instruction). Four storefront designs (Orbit,
Poster, Stage, Drop) come with the Scale plan alone; the landing says so. 13 unused icons gone.
- Backend, merchant-fe and landing rebuilt; they and `mcp` recreated, the API away for about
  13 seconds. control-panel alias-tagged and not recreated, Caddy untouched, no env change,
  no migration: no store on Launch used one of the four.
- **Rollback was safe:** nothing stored changed its shape since `manual-20261231-2242`.
- After: healthy, no error lines; every store's public settings identical to those read before;
  44 shop and product pages on a computer and a phone, previews of the four refused on Launch
  stores, the two demo stores that show them unchanged; the hosts of §11.7.

**Before that, `manual-20261231-2242`** (2026-12-31, switched 22:45 UTC; the
owner's approval). Themes are gone: a store has a brand and six designs of its own.
AI apps can add products, with a permission of their own. Four new demo stores.
- All four images rebuilt, all five app containers recreated, Caddy not restarted, no env
  change. **With a migration,** so backend and `mcp` were stopped first: the database
  exported, read back and compared (identical), then migrated; a second run found
  nothing to do and only the expected fields had changed. About 43 seconds away.
- **No going back:** the release before cannot read the migrated store settings. It was
  removed the same evening, with the export made for it (the owner's request).
- The addresses of the first four demo stores forward to the new ones (§11.11).
- After: healthy, no error lines; every store's main pages on a computer and a phone
  beside photographs taken before; the hosts and storefronts of §11.7; one test alert delivered.

**Before that, `manual-20261229-0140`** (2026-12-29, switched
01:41 UTC; the owner's instruction). Muse can register itself, which its custom
connectors do instead of naming a published document: the owner's first attempt, at
01:29 UTC on `0105`, never reached the sign-in page. `POST /oauth/register` on
auth.storebaze.com answers only for Muse's two return addresses, with one fixed public
id (`storebaze-muse`), and stores nothing. Refused registrations, sign-ins and token
requests are logged (`docker logs storebaze-backend | grep "core oauth"`).
- Backend and landing rebuilt; they and `mcp` recreated. merchant-fe and control-panel
  alias-tagged and not recreated, Caddy untouched, no env change, no migration.
- Before: the database exported and read twice (identical), the uploads hashed; 16 test
  suites (1,414 checks); a full connection as Muse with each return address; the MCP
  SDK's own client, which registers only when it has no published document; the tools and
  instructions Claude, ChatGPT and Grok receive are identical to the release before.
- After: healthy, no error lines, uploads identical; only sign-in records and the four
  theme records (rewritten at every boot) differ in the database. On the live server
  Claude, ChatGPT and Grok start a sign-in with their own published identity and never
  register; Muse registers and reaches the approval page; other addresses are refused.
  The API answered 12 seconds after the switch.
- A session in the Muse app itself is the owner's to run.

**Before it: `manual-20261229-0105`** (2026-12-29, switched
01:07 UTC; the owner's instruction). Muse, Meta's agent app, can connect to every
store, like Claude, ChatGPT and Grok: `muse.ai` joins the list of AI apps allowed to
sign in, and the website and Settings › AI apps name it. A refused sign-in is now
logged with the app and the return address it gave (`authorize refused`).
- Backend, merchant-fe and landing rebuilt; they and `mcp` recreated. control-panel
  alias-tagged and not recreated, Caddy untouched, no env change, no migration.
- Before: the database exported and read twice (identical), the uploads hashed; 16
  test suites on private databases; a full connection with Muse's own published
  document (sign-in, consent, renewal, all 26 tools, a step-up, an upload link); what
  Claude, ChatGPT and Grok receive compared with the release before (the same, plus
  `muse` as a possible value in one tool's output).
- After: six containers healthy, no error lines, 26 tools, uploads identical, and of the
  database only sign-in records and the four theme records (rewritten at every boot)
  differ. Sign-in starts for all four apps; look-alike and unregistered addresses are
  refused. The API answered 13 seconds after the switch.
- One of the first page views got a 520 for one script. The server answered 400 of 400
  requests in 10 ms and Cloudflare's Toronto location 80 of 80 in under 0.31 s;
  uncached files through its Montréal location were slow at the time (up to 10 s).
- A session in the Muse app itself is the owner's to run.

**The five releases of 2026-12-26** are in the table: Launch without AI credits and
who StoreBaze is for (`0041`), the AI apps video with Grok named on the website
(`0056`) and in Settings › AI apps (`0113`), and two home page releases (`0340`,
`0759`).

**Before them: `manual-20261225-0523`** (2026-12-25, switched
05:24 UTC; the owner's instruction). Grok can connect to every store, like Claude
and ChatGPT: `grok.com` joins the list of AI apps allowed to sign in.
- Backend rebuilt; it and `mcp` recreated. merchant-fe, landing and control-panel
  alias-tagged and not recreated, Caddy untouched, no env change, no migration.
- Before: the database and the uploads backed up and checked; 16 test suites on
  private databases, all 26 tools under Grok's identity, and what Claude and ChatGPT
  receive compared with the release before (the same, plus `grok` as a possible value
  in one tool's output).
- After: six containers healthy, no error lines, 26 tools for every store, pages,
  settings, connections and uploads unchanged (compared), 64 page views without a
  fault. Sign-in starts for Grok, ChatGPT and Claude; look-alike addresses are refused.
  The API answered 13 seconds after the switch.
- A session in the Grok app itself is the owner's to run.

**Before it: `manual-20261225-0353`** (2026-12-25, switched
03:54 UTC). Landing only:
`https://storebaze.com/troubleshooting` tells merchants to find StoreBaze in
Claude's directory, with the address as the fallback. Only `landing` was
recreated (answering again after 1.2 seconds); the other images were alias-tagged,
no env change, no migration. Checked: six containers healthy, no error lines, the
site's pages, the four demo stores, the API and the MCP addresses, and the new page
on the live site at 1280 and 390 px.

**Before that: `manual-20261225-0310`** (2026-12-25, switched
03:11 UTC). Two small changes:
- the MCP gateway no longer marks `get_connection_info` as ChatGPT's profile tool,
  which must answer in another shape;
- `https://storebaze.com/troubleshooting` has ChatGPT's current steps for adding
  StoreBaze.
- Backend and landing rebuilt; those and `mcp` recreated. merchant-fe and
  control-panel alias-tagged and not recreated, Caddy untouched, no env change, no
  migration.

Before: `smokeMcpGateway` 54, `smokeCoreKernel` 137, `smokeCoreImages` 125 and
`smokeCoreReads` 62 on a private database, and the landing build. After: six
containers healthy, no error lines, 26 tools for every store, the connections, pages
and settings of every store unchanged (compared), 64 page views without a fault, and a
question answered through the existing connection in Claude and in ChatGPT. The API
answered 13 seconds after the switch.

**Before it: `manual-20261225-0121`** (2026-12-25, switched
01:23 UTC). Two changes for Anthropic's
directory:
- the introduction the MCP gateway sends to AI apps says where in StoreBaze admin
  the merchant does what no tool does, and nothing about the app's other tools;
- a public help page, `https://storebaze.com/troubleshooting`, in the sitemap and
  linked from the footer and `/features`.
- Backend and landing rebuilt; those and `mcp` recreated. merchant-fe and
  control-panel alias-tagged and not recreated, Caddy untouched, no env change, no
  migration.

Before: `smokeMcpGateway` 54 and `smokeCoreImages` 125 on a private database, the
landing build, the page at four widths. After: six containers healthy, no error
lines, the new introduction and 26 tools for every store read from the running
gateway, 64 page views without a fault, and a question in Claude answered with the
right places in the admin. The API answered 13 seconds after the switch.

**Before it: `manual-20261224-2326`** (2026-12-24, switched
23:27 UTC). AI apps prepare storefront changes **for every store** (CORE-602,
the owner's instruction of 2026-12-24), in two steps the same evening:
- **`manual-20261224-2319`** (23:21 UTC): `CORE_STOREFRONT_EDITING_STORES=*` on
  the backend and `mcp`. ChatGPT and Claude each see only the file field they can
  fill, so a picture made or edited in ChatGPT arrives directly. Settings › AI apps
  explains pictures. The site, Terms and Privacy Policy (dated December 24, 2026)
  no longer say that AI apps only read. Backend, merchant-fe and landing rebuilt;
  those and `mcp` recreated.
- **`manual-20261224-2326`**: Claude gets the one-time upload link at once and
  sends the file itself. Backend rebuilt; only it and `mcp` recreated.
- control-panel alias-tagged, Caddy untouched, no migration.
- **`CORE_CLAUDE_FILE_TRANSFER` stays unset** (the owner, 2026-12-25): Claude's
  pictures come through the one-time upload link. Turning it on needs
  `mcp.storebaze.com` as an approved file host in Anthropic's directory first.
- **To limit or stop it** without a release: store ids instead of `*` (empty =
  none) in both env files and recreate `backend mcp`, or at once with the database
  switch (`scripts/coreSwitch.js`).

Before: the Core, sign-in, tenant, people-security and Page Builder suites on a
private database. After: six containers healthy, no error lines, 26 tools for every
store read from the running gateway, every store's live pages and settings
unchanged (compared), 64 page views without a fault; pictures made and edited in
both apps sent to a test store and removed again.

**Before it: `manual-20261224-1945`** (2026-12-24, switched
19:49 UTC). AI apps prepare storefront changes with the Page Builder's own
functions (CORE-601, CORE-602), **for one test store only** (the owner's
instruction of 2026-12-24); every other store keeps the 17 read-only tools it
had. Also, for every store: uploaded pictures show in the Card and Testimonial
blocks (merchant-fe `0b241cc`), and the connect page says that storefront
changes wait for the merchant's save (landing `c0c4760`).
- **Backend, merchant-fe and landing rebuilt; those and `mcp` recreated;**
  control-panel alias-tagged, not recreated. Caddy untouched. No migration; two
  new collections (waiting changes, upload links). Demo stores not reseeded.
- **Env, on the backend and `mcp`:** `CORE_STOREFRONT_EDITING_STORES`, the same
  store id in both (empty = no store, `*` = every store; a malformed value stops
  the start). `mcp` also has the backend's `PEXELS_API_KEY`. The files before the
  change are beside them, `.bak-20261224-core602`.
- **Compose:** `mcp` mounts `/root/uploads`. Images wait in `/uploads/.incoming`,
  which is not served (404).
- **To turn it off** without a release: empty the variable in both files and
  recreate `backend mcp`, or at once with the database switch
  (`scripts/coreSwitch.js`). To open it to every store: `*`, only with the
  owner's word.

Before the switch: the Core, Page Builder, account and campaign suites on a
private database; an unlisted store's tool list compared with the released code,
identical; the release images started with a good and a malformed store list, and
the storefront image browsed against the live API. After: six containers healthy,
no error lines, the gate read from the running gateway (26 tools for the test
store, 17 for the others), 48 page views without a fault, the test store's pages
unchanged.

**Before it: `manual-20261224-0718`** (2026-12-24, switched
07:20 UTC). Several shipping accounts, the postal code check and the
storefront loader (the owner's approval of 2026-12-24). Backend (and `mcp`)
`58f59ed`: a parcel's postal code must belong to the province or state chosen
(`56c1014`); carrier labels go through a provider adapter, Shippo the only
provider (SHIP-701 `c12b41f`, SHIP-702 `dbfc9a1`); the merchant chooses which
connected accounts are asked for rates (the UPS-free part of SHIP-704,
`58f59ed`). Merchant-fe `87c6652`: the same in the label dialog (`87c6652`),
the checkout's postal code messages (`060903e`), and "Loading..." instead of
the StoreBaze logo for a store without its own (`35514ca`).
- **Backend and merchant-fe rebuilt; backend, `mcp` and merchant-fe
  recreated;** landing and control-panel alias-tagged (the running containers'
  images checked first), not recreated. No env change, no migration, Caddy
  untouched. Demo stores not reseeded.
- **One index added at boot:** `shippingconnections` `storeId_1_provider_1`,
  beside the old `storeId_1`. The old one is dropped later by
  `scripts/reindexShippingConnections.js` (dry run by default), before a
  second provider is opened to any store. Not run yet.

Before the switch: the backend's shipping, order, refund, email, account and
Core suites, and an upgrade and rollback rehearsal, on a private database; the
release image loaded with the network off (Shippo its only provider, no test
carrier in it); the merchant-fe bundle holds the production API URL and the
Stripe key.

During it, asked about once a second: the API answered 502 for a few seconds
and the storefronts for about one.

After: all six containers healthy, restarts 0, no error lines; storebaze.com
200, www 301 to it, the API health 200, control 307, the four storefronts with
their own titles, the Core endpoints, `mcp` with 17 tools; every collection's
count as before and the index above the only difference. Our own store's Shippo
connection unchanged, its credential accepted by a free read of Shippo. In a
browser, on the live pages: a postal code of another province refused at
checkout; "Loading..." on the stores without a logo, their own logo on the
others; the label dialog with one account and with three, its API answered by a
local test backend, since production has one provider and no parcel order.

Rollback: `manual-20261219-0350`, backend, `mcp` and merchant-fe together (the
new orders page needs the new backend for *Carrier rates*). No data step; the
added index can stay. It takes back the postal code check and the loader too;
to keep those, build `56c1014` and `060903e`. The droplet keeps only `0718` and
`0350` (plus `storebaze-caddy:local`): `0919` was removed by tag (§11.8), about
0.6 GB of disk.

Before that, production ran `manual-20261219-0350` (2026-12-19, switched
03:53 UTC). The checkout redesign (the owner's request of 2026-12-18).
Merchant-fe `7812f45`: the checkout page redesigned for every storefront
(presentation only), the Page Builder's Add block dialog above the preview,
the tax rate in Order Details (8.25%, not 825.00%). Backend (and `mcp`)
`590dde5`: the demo seeder writes complete orders — pickup location or
delivery address, distance, fee, tax — and keeps product, category and hub
ids from now on; `scripts/seedStudioPresentation.js`, presentation data for
our own store. No application backend code or schema changed.
- **Backend and merchant-fe rebuilt; backend, `mcp` and merchant-fe
  recreated;** landing and control-panel alias-tagged (the running containers'
  images checked first), not recreated. No env change, no migration, Caddy
  untouched.
- **The first boot reseeds the four demo stores** (`DEMO_DATA_VERSION` 3), so
  their product ids changed once, at this release.
- **After the switch, by hand:** `scripts/seedStudioPresentation.js` in the
  backend container, a dry run and then `--apply`. `--apply` again replaces
  its own rows with a fresh set; `--remove` takes them out. It never runs at
  boot.

Before the switch: the upgrade rehearsed on a private database (seeded by the
old release, then booted on the new one twice: demo stores reseeded once, the
second boot changed no store); the affected stores' documents backed up on the
droplet; the merchant-fe bundle holds the production API URL and the Stripe
key.

After: all six containers healthy, restarts 0, no error lines since the
switch, `mcp` with 17 tools; storebaze.com 200, www 301 to it, the API health
200, control 307, every storefront with its own title. A per-store fingerprint
of the whole database before and after: only the demo stores and the Studio
presentation rows changed, every other store identical. The 172 seeded orders
checked against their products, variants, customers, hubs, totals, tax and the
`Order` model. In a browser, with writes blocked: the checkout on five
storefronts at 1440 and 390, Order Details on the four demo stores, the Add
block dialog in the three previews.

Rollback: `manual-20261218-0919` (its backend reseeds the demo stores with its
own data at boot; the Studio presentation rows stay, and need this release's
script to be removed). The droplet keeps only `0350` and `0919` (plus
`storebaze-caddy:local`): `0859` was removed by tag (§11.8).

Before that, production ran `manual-20261218-0919` (2026-12-18, switched
09:24 UTC). StoreBaze Core says what AI apps can do today (the owner's
request of 2026-12-18): a permission no Core tool uses yet — every
Make-changes one, and Email marketing — is marked "Coming soon". Backend (and
`mcp`) `1ae398b`: each scope's `comingSoon`, read from the capability
registry, in the consent summary, Settings › AI apps and the connection
email. Merchant-fe `0d3b16f`: Settings › AI apps shows it. Landing `f416883`:
the consent page shows it, and the marketing copy no longer says "run your
store" from an AI app.
- **Backend, merchant-fe and landing rebuilt; backend, `mcp`, merchant-fe and
  landing recreated;** control-panel alias-tagged from `0859` (the running
  container's image checked first), not recreated. No env change, no
  migration, Caddy untouched.

Before the switch: the release images of the landing and merchant-fe run
locally, the consent page and Settings › AI apps checked in a browser with
every StoreBaze API answer mocked (1280 and 390 wide: the marks, the wording,
no sideways scroll, no page errors); the merchant-fe bundle holds the
production API URL and the Stripe key.

After: all six containers healthy, restarts 0, no error lines since the
switch, demo stores up-to-date: 4, `mcp` with 17 tools; storebaze.com 200, www
301 to it, the API health 200, control 307, the four storefronts with their
own titles, the Core endpoints; the new home-page wording live.

Rollback: `manual-20261218-0859`. The droplet keeps only `0919` and `0859`
(plus `storebaze-caddy:local`): `0520` and `0408` were removed by tag
(§11.8), about 1.7 GB of disk.

Before that, production ran `manual-20261218-0859` (2026-12-18, switched
09:03 UTC). The public-information review (the owner's request of
2026-12-18). Landing `0656538`: what both plans include on the pricing cards,
hello@ and support@ on the site, STOREBAZE INC. in the structured data, the
sign-up page's sender line under the marketing checkbox, and the Terms,
Privacy Policy and Acceptable Use Policy of December 18, 2026, each opening
with "Changes in this version". Backend (and `mcp`) `83a504a`: legal versions
2026-12-18, platform email replies to support@, no `X-Powered-By`.
Merchant-fe `a892095` and control-panel `6d63abc`: no `X-Powered-By`. This
repo `f76865f`: the Caddyfile drops the proxy's `Via` header on every site.
- **All four services rebuilt; backend, `mcp`, merchant-fe, landing and
  control-panel recreated.** No env change, no migration. Caddy reloaded from
  a copy as in §11.11 (validated first; the running config equalled the file
  on disk; same inode; not restarted).

Before the switch, in the release images with the network blocked: the
backend's legal versions, the `x-powered-by` switch and the Reply-To (a
stubbed send: platform email from system@ replies to support@, the contact
form's own Reply-To kept); the three Next.js images answering without
`X-Powered-By`; the landing pages' new text, the sign-up line in the bundle,
the JSON-LD; the merchant-fe bundle holds the production API URL and the
Stripe key.

After: all six containers healthy, restarts 0, no backend error since the
switch, demo stores up-to-date: 4, `mcp` with 17 tools; storebaze.com 200, www
301 to it, the API health 200, control 307, the four storefronts with their
own titles, the Core endpoints; no `X-Powered-By` or `Via` on storebaze.com,
api., auth., mcp., control. or a storefront; the three legal pages dated
December 18, 2026.

Rollback: `manual-20261218-0520` (the Caddyfile has its own backup,
`Caddyfile.bak-20261218`, §11.11). `0408` is still on the droplet: removing
it waits for the owner.

Before that, production ran `manual-20261218-0520` (2026-12-18, switched
05:22 UTC). Shipping zones in use or drafts, and the Shipping page's final
touches (the owner's request of 2026-12-18). Backend (and `mcp`) `57bff2b`: a
zone reaches checkout only with somewhere to ship to and a rate that is on,
named and priced; anything less is saved as a draft and never offered, and a
draft zone no longer hides its country's rates. Merchant-fe `b62fe82`: each
zone says "In use" or "Draft" and what it still needs; Cancel and Save
Settings at the end of the page as on Hubs (the floating save bar removed),
with a question before leaving with unsaved changes; helper text on the page,
longer help in "More about …" sections, info buttons only for advanced
settings, drawn above the sidebar and inside the screen.
- **Backend, `mcp` and merchant-fe recreated.** Landing and control-panel
  alias-tagged from `0408`, not recreated. No env change, no migration, Caddy
  untouched. Stored prices, permissions and the live-rates notice unchanged.
- **One store's checkout could have changed: none did.** In the database,
  counts only: one store with shipping settings, its one zone has no rate, so
  it was not offered before and is a draft now; no flat rate without a price.

Before the switch, on a private database with the network blocked: the
backend's shipping suites (rates with drafts, settings, live rates, the hub
switch, domestic parcels, access, orders, parcels, product shipping,
fulfilment, label purchase, labels, voids, webhooks, reconciliation, the
connection) and the frontend's mirror of the rate engine; in a browser, drafts
saved and finished, Cancel, the question before leaving, a stale tab told to
reload, info buttons by click and by tap in four themes at seven widths;
`npm run build`; the bundle holds the production API URL, the Stripe key and
the new page text, and not the old save bar.

After: backend and `mcp` healthy (17 tools), merchant-fe healthy, restarts 0,
no error since the switch; storebaze.com 200, the API health 200, control 307,
the four storefronts, the Core endpoints; two demo owners in a browser with
every write blocked, at 1440 and 390: the menu, the Hubs page, the Shipping
page with Cancel and Save Settings off until a change, a zone added on the
page (never saved) marked Draft, an info button on top and inside the screen,
the question before leaving, Cancel removing the zone; no overflow, no page
error.

Cleanup after: releases `20261217-2234`, `20261217-2316` and `20261218-0314`
removed by tag (§11.8), about 1.5 GB of disk; the droplet keeps `0520` and
`0408`.

Rollback: `manual-20261218-0408`.

Before that, production ran `manual-20261218-0408` (2026-12-18, switched
04:10 UTC). Merchant-fe `b4dc6a1`: the Shipping page as four steps (shipping
hubs; zones and rates; packages and labels; checkout preview) with shorter
labels, info buttons and a save bar that stays in reach; a zone uses all
shipping hubs or specific ones; Hubs sits above Shipping in the admin menu.
- **Only merchant-fe recreated.** Backend (and `mcp`), landing and
  control-panel alias-tagged from `0314`, not recreated. No env change, no
  migration, Caddy untouched. Saved settings, permissions and the live-rates
  notice unchanged.

Before the switch, on a private database with the network blocked: the four
themes at 1440 and 390; both pages from 320 to 1440 with no overflow or page
error; info buttons by tap; the save bar above the phone tab bar; a stale tab
told to reload; label-only and shipping staff views; saving through the page
leaves the stored settings identical; checkout in the four themes; the
frontend's rate, delivery-amount and pricing checks; `npm run build`; the
bundle holds the production API URL, the Stripe key and the new page text.

After: the storefront answering in about 4 s, restarts 0; storebaze.com 200,
the API health 200, control 307, the four storefronts, the Core endpoints;
two demo owners in a browser with every write blocked, at 1440 and 390: the
menu reads Storefront, Hubs, Shipping, Payment; the Shipping page's four steps,
the hubs list, the cost note, the checklist as neutral notes, the Shippo card
in step 3, an info button opening on screen, no save bar until a change, no
overflow, no page error.

Rollback: `manual-20261218-0314`.

Before that, production ran `manual-20261218-0314` (2026-12-18, switched
03:16 UTC). The Hubs and Shipping pages made clearer for a first-time
merchant (the owner's request of 2026-12-17). Backend (and `mcp`) `08a24db`:
a hub's parcel shipping can be switched from either page, one setting behind
both (`PUT /api/shipping/settings/locations/:locationId`). Merchant-fe
`930306a`: "Delivery" is now **Hubs** in the admin menu (same address
`/admin/delivery`); each hub shows Pickup, Local delivery and Parcel shipping;
minimum order and free delivery are set in one place; the map location is
found from the address on save; errors appear beside each field; the
Shipping page explains hubs, zones, rates and what the customer pays versus
the label; features that are off show as neutral notes.
- **No env change, no migration.** Landing and control-panel alias-tagged from
  `2316`, not recreated. Caddy untouched.
- **What stays off:** parcel shipping and live carrier rates in every store
  until its administrator turns them on; parcels between countries.
- **Prices unchanged:** the page converts stored minimum/free-delivery amounts
  without changing what customers pay (checked on every demo store's 90 quotes
  before and after saving, and on 4,000 generated hubs).

Before the switch:
- on a private database with the network blocked: the shipping and delivery
  suites, and the new switch's suite; the four demo stores saved through the
  new page with all 360 quotes unchanged; both pages at seven widths; the
  storefront to checkout in the four themes at 1280 and 390;
- `npm run build`; the merchant-fe bundle holds the production API URL, the
  Stripe key and the new page text;
- the loaded images on the droplet are `linux/amd64` with the built commits.

After:
- backend answering in about 6 s, "Shippo stores allowed: every store",
  "Parcels between countries: off"; `mcp` healthy with its 17 tools; the
  storefront answering in about 4 s; restarts 0; no error since the switch;
- storebaze.com 200, the API health 200, control 307; the four storefronts;
  the Core endpoints; the new route `401` without a session;
- two demo owners in a browser with every write blocked, at 1440 and 390: the
  Hubs page (the menu says Hubs, three services per hub, parcel shipping off)
  and the Shipping page (the steps, the hubs list, the explainer, the setup
  list as neutral notes), no overflow, no page error;
- in the database, counts only: no store with parcel shipping or live rates on,
  no shipping settings saved yet, no label, no parcel order.

Rollback: `manual-20261217-2316`.

Before that, production ran `manual-20261217-2316` (2026-12-17, switched
23:19 UTC). StoreBaze Shipping's launch (SHIP-603, the owner's decision that
day): **every store may connect Shippo.** Backend (and `mcp`) `e8810d6`: the
Terms and Privacy versions `2026-12-17`. Landing `c38d0f7`: shipping on the
site (`/features`, the home grid and FAQ, `/compare`, the JSON-LD), a new
`/llms.txt`, and the Terms and Privacy Policy of 2026-12-17 with Shippo.
- **Env change:** in the backend's env file, `SHIPPO_CONNECT_STORES=*` (it held
  the one test store). Backup `.env.production.bak-20261217-shippo-all` beside
  it (mode 600); every other line checked unchanged by hash.
- **What stays off:** live carrier rates in every store until its administrator
  turns them on; parcels between countries (`SHIPPING_CROSS_BORDER` unset).
- **Untouched:** merchant-fe and control-panel alias-tagged from `2234`, not
  recreated. Caddy untouched; no migration.

Before the switch:
- the landing build, and a browser check at seven widths (no overflow, no page
  errors, the new text present);
- inside the release backend image, with no network: the legal versions, the
  gate accepting `*` and any store, parcels between countries off, Node 24.24.0;
- the release landing image run locally: the pages, `llms.txt` (`text/plain`)
  and the sitemap;
- the loaded images on the droplet are `linux/amd64` with the built commits.

After:
- backend answering in about 6 s, "Shippo stores allowed: every store",
  "Parcels between countries: off"; `mcp` healthy with its 17 tools; landing
  serving in about 4 s; restarts 0; no error since the switch;
- storebaze.com 200, www 301, the API health 200, control 307; the four store
  titles; the Core endpoints; the new landing text through Cloudflare;
- two demo owners (reads only): the Shippo panel available, not connected,
  manageable by the owner; live rates off; the demo stores' public
  `shippingAvailable` and `shippingCrossBorder` false;
- in the database, counts only: no store with parcel shipping or live rates on
  yet, the one existing connection unchanged, no label, no parcel order;
- the Shippo webhook address in no Caddy or backend log line.

Rollback: `manual-20261217-2234` (code), and the env backup above (the gate).

Before that, production ran `manual-20261217-2234` (2026-12-17, switched
22:35 UTC). Backend (and `mcp`) `3de9821`: StoreBaze Shipping SHIP-502's saved
live prices.
- **What it adds:** live carrier prices are saved in the database
  (`shippingsavedrates`), each store's own, for six hours, then deleted by
  MongoDB; no capacity is shared between stores; a store's are deleted when it
  disconnects Shippo or is purged; an alert to StoreBaze past 100,000.
- **What stays off:** live rates and parcel shipping in every store; only the one
  test store may connect Shippo.
- **Untouched:** merchant-fe, landing and control-panel alias-tagged from `2036`
  (after checking each running container uses that image), not recreated. Caddy
  untouched; no env file changed; no migration. The `shippingsavedrates`
  collection and its two indexes were created at start.

Before the switch:
- on a private database with the network blocked, the 29 shipping, order and
  Core suites; the tenant suite's two known delivery-quote failures unchanged;
- inside the release backend image, with no network: the routes, the new model
  and its indexes, on Node 24.24.0;
- the loaded image on the droplet is `linux/amd64` with the built commit.

After:
- backend answering in about 6 s, "Shippo stores allowed: 1"; `mcp` healthy with
  its 17 tools; demo stores up to date (no re-provision); restarts 0; no error
  since the switch;
- storebaze.com 200, www 301, the API health 200, control 307; the store
  titles; the Core endpoints; the settings route `401` without a session; the
  checkout quote answering;
- `shippingsavedrates` with its indexes (`storeId`; `expiresAt`, TTL 0), empty;
  live rates off in every store; the test store still connected; no label.

The Core test alert was not sent this time.

**`2234` had no rollback image on the droplet** (it is now the rollback of
`2316`). Once it was verified, the owner had every earlier release removed (2026-12-17): 52 old
tags (19 images, by name, as in §11.8) and the build cache left by Caddy's
builds. Disk use fell from 16.97 GB to 8.77 GB (8.20 GB freed). Kept: the four
images of this release, `storebaze-caddy:local`, the six containers, Caddy's two
volumes, the uploads, the env files and their backups, and the data backups.
Rolling back now means rebuilding a commit (§11.4 – §11.5); from the next
release on, this one is its rollback as usual.

Before that, production ran `manual-20261217-2036` (2026-12-17, switched
20:38 UTC). Backend (and `mcp`) `14e5834`, merchant-fe `1c94a2d`: StoreBaze
Shipping SHIP-405, 406, 501, 502 and the access checks of SHIP-601.
- **What it adds:** tracking of carrier labels (Shippo's webhooks at
  `/api/webhooks/shippo/<connection>`, and a job every 10 minutes that also
  settles unconfirmed purchases and refunds); live carrier rates at checkout, a
  switch of each merchant's, off by default, with Shippo's possible charges
  accepted first and a daily limit; a notice about Shippo's fee beside Get rates.
- **What stays off:** live rates and parcel shipping in every store; only the one
  test store may connect Shippo.
- **Untouched:** landing and control-panel alias-tagged from `0818` (after
  checking each running container uses that image), not recreated. Caddy
  untouched; no env file changed; no migration. Three label indexes were
  created at start.

Before the switch:
- on a private database, the 27 shipping, order and Core suites; the tenant
  suite's two known delivery-quote failures unchanged;
- a browser check against a local Shippo stand-in, 32/32;
- inside the release backend image, with no network: the routes, the webhook
  address and the live-rate default (off) on Node 24.24.0;
- the merchant-fe bundle carries the API URL, the live publishable key and the
  new notice;
- the loaded images on the droplet are `linux/amd64` with the built commits;
- no email campaign was being sent.

After:
- backend answering in about 2 s, "Shippo stores allowed: 1"; `mcp` healthy with
  its 17 tools; merchant-fe healthy in 6 s; demo stores up to date (no
  re-provision); restarts 0;
- storebaze.com 200, www 301, the API health 200, control 307; the store
  titles; the Core endpoints;
- the settings and label routes `401` without a session; the webhook address
  answers `200` to an unknown connection, by design;
- live rates off in every store, and offered to the test store only;
- in a browser as two demo owners, every write blocked, 20/20: Shipping, Orders,
  Events and checkout, 1440 and 390 px with no overflow and no page errors;
- the label job's first run; no warning or error since the switch, and no
  webhook address or token in any log;
- the test store's two tracking webhooks registered with Shippo (free). No
  price, label or address check was asked of Shippo.

The Core test alert was not sent this time.

`manual-20261217-0818` was its rollback (removed with the other earlier releases).
It ignores what `2036` adds; once a store has a live rate, that store's Shipping
settings do not save on `0818` until the rate is changed or removed.

Before that, production ran `manual-20261217-0818` (2026-12-17, switched
08:23 UTC). Backend (and `mcp`) `11a68c9`, merchant-fe `7687c84`: StoreBaze
Shipping SHIP-308, SHIP-403 and SHIP-404.
- **What it adds:** parcels stay within one country
  (`SHIPPING_CROSS_BORDER` unset means off); on a parcel order, buying a
  carrier label with the store's own Shippo account, then printing or voiding
  it.
- **What stays off:** everything above is reachable only by a store with a
  Shippo account, and one test store may connect one. A label bought there is
  real and billed by Shippo to that account.
- **Untouched:** landing and control-panel alias-tagged from `0230` (after
  checking each running container uses that image), not recreated. Caddy
  untouched; no env file changed; no migration. The new `shippinglabels`
  collection and its indexes were created at start.

Before the switch:
- on a private database, the shipping suites (the new printing and voiding
  suite 79/79); the tenant suite's two known delivery-quote failures unchanged;
- a browser check against a local Shippo stand-in, 25/25;
- inside the release backend image, with no network: the label routes load on
  Node 24.24.0;
- the merchant-fe bundle carries the API URL and the live publishable key;
- the loaded images on the droplet are `linux/amd64` with the built commits;
- production held no shipping settings and no parcel order.

After:
- backend healthy in about 6 s, "Shippo stores allowed: 1"; `mcp` and
  merchant-fe healthy; restarts 0; no errors in the logs;
- storebaze.com 200, www 301, the API health 200, control 307; the store
  titles; the Core endpoints;
- the four label routes `401` without a session; the two unique label indexes
  exist; no label exists;
- in the backend, for the test store, with an order held in memory only: a free
  rate quote within Canada answered, and one to the United States refused;
- in a browser as a demo owner, every write blocked: the orders page and
  `/admin/shipping` with no carrier button, 1440 and 390 px with no overflow
  and no page errors.

The Core test alert was not sent this time.

`manual-20261217-0230` is the rollback. It ignores the new collection; once a
label has been bought, rolling back hides it from the admin.

Before that, production ran `manual-20261217-0230` (2026-12-17, switched
02:33 UTC). Backend (and `mcp`) `c1a9df7`, merchant-fe `d688f7b`: StoreBaze
Shipping SHIP-401 and SHIP-402 (Phase 4).
- **What it adds:** packages on the admin Shipping page, and Carrier rates on a
  parcel order. Both appear only to a store with a Shippo account.
- **What stays off:** connecting Shippo for every store (`SHIPPO_CONNECT_STORES`
  was empty at the switch and lists one test store since the env change below),
  so no merchant sees either. Nothing in it buys a label.
- **Untouched:** landing and control-panel alias-tagged from `0357` (after
  checking each running container uses that image), not recreated. Caddy
  untouched; no env file changed; no migration.

Before the switch:
- on a private database, the backend suites, base `ec0105b` then the branch,
  equal (the new label suite 121/121);
- a browser check of the new dialog against a local Shippo stand-in, 30/30;
- inside the release backend image, with no network: the new routes load on
  Node 24.24.0;
- the merchant-fe bundle carries the API URL and the live publishable key;
- the loaded images on the droplet are `linux/amd64` with the built commits.

After:
- backend healthy in about 6 s, logging "Shippo stores allowed: 0";
- `mcp` healthy with its 17 tools; demo stores up to date (no re-provision);
- merchant-fe healthy; restarts 0; no errors in either log;
- storebaze.com 200, www 301, the API health 200, control 307;
- the four demo titles, each store's `shippingAvailable` false;
- the Core endpoints;
- the three new routes `401` without a session;
- as two demo owners (reads only): Shippo not connected and not available; no
  packages; the label screen `404` for an unknown order and `400 NOT_A_PARCEL`
  for a delivery order;
- in a browser as the same owners, every write blocked: an order opened with no
  Carrier rates button, `/admin/shipping` with no Packages card, 1440 and 390 px
  with no overflow and no page errors.

The Core test alert was not sent this time.

`manual-20261216-0357` is the rollback. What this release stores is additive
(`packages` in the shipping settings), and `0357` ignores it.

**Env change, 2026-12-17 04:42 UTC** (same image, no new tag). The backend env
gained the Shippo OAuth client id and secret, and `SHIPPO_CONNECT_STORES` now
lists the one test store. The Shippo credential key was replaced by a new key
version; the old version was removed, since no stored credential used it. The
new values were checked with the image's own parsers before the switch
(`docker compose run --rm --no-deps backend`, which reads the env file as
compose does). Only the backend was recreated: healthy in about 6 s, "Shippo
stores allowed: 1", no error lines. `mcp` was not recreated: its env has no
Shippo settings. Every other store still cannot connect Shippo.

**Env change, 2026-12-17 05:14 UTC** (same image). The test store was deleted
at the owner's request, so `SHIPPO_CONNECT_STORES` is empty again ("Shippo
stores allowed: 0"); only the backend was recreated.

**Env change, 2026-12-17 05:36 UTC** (same image). `SHIPPO_CONNECT_STORES`
lists the recreated test store ("Shippo stores allowed: 1"); only the backend
was recreated, healthy in about 6 s with no error lines.

Before that, production ran `manual-20261216-0357` (2026-12-16, switched
04:01 UTC). Backend (and `mcp`) `8e85b85`, merchant-fe `b9edd80`: StoreBaze
Shipping Phases 2 and 3.
- **What it adds:** the admin Shipping page with the Shippo connection;
  parcel shipping (zones and rates, the product Shipping card, shipping at
  checkout, Mark as shipped with tracking); each parcel order line keeps its
  weight.
- **What stays off:** parcel shipping until a store turns it on; connecting
  Shippo for every store (`SHIPPO_CONNECT_STORES` is empty).
- **Untouched:** landing and control-panel alias-tagged from `0517`, not
  recreated; Caddy untouched; no migration.
- **Backend env changed:** backed up to `.env.production.bak-20261216-shippo`,
  then three keys added:
  - `SHIPPO_TOKEN_KEYS` (fresh, generated on the droplet, never printed);
  - `SHIPPO_TOKEN_KEY_CURRENT`;
  - `SHIPPO_CONNECT_STORES` (empty).

  Key names were compared with the backup; nothing else changed. The Shippo
  OAuth client id and secret are not set yet: the owner adds them.

Before the switch:
- the shipping and order suites on the branch, against a private database;
- inside the release backend image, with no network:
  - the changed modules loaded on Node 24.24.0;
  - a malformed `SHIPPO_CONNECT_STORES` stopped the boot (exit 1, the value not
    printed), and an empty one logged no store allowed;
  - the Shippo client suite passed (59/59);
- the merchant-fe bundle carries the API URL and the live publishable key;
- the loaded images on the droplet are `linux/amd64` with the built commits.

After:
- backend healthy in about 6 s, logging "Shippo credential keys loaded" and
  "Shippo stores allowed: 0";
- `mcp` healthy with its 17 tools; demo stores up to date (no re-provision);
- merchant-fe healthy in 9 s; restarts 0, no log errors;
- storebaze.com 200, www 301, the API health 200, control 307;
- the four demo titles, each store's `shippingAvailable` false;
- the Core endpoints; the Shippo OAuth routes 400 without their sealed values;
- as two demo owners (reads only): the Shippo connection not connected and not
  available, parcel shipping off; `/admin/shipping` rendered at 1440 and 390 px
  with no overflow and no page errors, every write blocked in the browser.

The Core test alert was not sent this time.

`manual-20261213-0517` is the rollback. What this release stores is additive:
shipping settings, product shipping details, parcel orders and Shippo
connections. `0517` knows none of them, and would not update a parcel order
placed after the switch. Its env needs no change: it ignores the `SHIPPO_*`
keys.

Before that, production ran `manual-20261213-0517` (2026-12-13, switched
05:29 UTC), backend (and `mcp`) `af39460` and merchant-fe `2d96d4e` —
StoreBaze Shipping Phases L1 and L2: local delivery priced by distance tiers
per hub, and StoreBaze's own printable fulfilment labels (pickup and local
delivery; 4 × 6, Letter, A4), names and addresses in any script. Landing and
control-panel alias-tagged from `0550` after checking each running container
uses that image, and not recreated; Caddy untouched; no env file changed.
Before the switch: 22 backend suites run inside the release image against a
private database, every count equal to the branch run (one suite first failed
because of the test preload, not the release — it loaded a module before the
suite's own Stripe stand-in; re-run without that, equal); the release
merchant-fe image on the laptop against the live API (still the previous
backend), 32/32 browser checks on the four demo stores, the same as a baseline
taken on production just before; the delivery settings backed up on the
droplet (`/root/backups/delivery-tiers-20261213/`, root only); the loaded
images' ids on the droplet equal the laptop's. After: backend healthy in about
3 s, `mcp` healthy with its 17 tools, demo stores up to date (no re-provision),
merchant-fe healthy, restarts 0, no log errors; storebaze.com 200, www 301,
the API health 200, control 307; the four demo titles; the Core endpoints; the
labels endpoint 401 without a session; the Core test alert delivered to both
addresses. Then the data migration (`scripts/migrateDeliveryTiers.js`, in the
image): dry run (database `storebaze`; 4 delivery settings, 8 hubs to give one
distance tier, 4 without a distance unit), `--apply` (4 documents updated), a
dry run finding nothing, the result compared with the backup document by
document (only the new `deliveryTiers` and `distanceUnit` differ; `updatedAt`
and the pre-L1 radius and fee unchanged), and `--apply` again seven minutes
later (nothing to do). Browser checks on the live demo stores: 40/40
storefront (the same delivery quotes as before the switch, now with the
distance unit; Place Order answered by the demo refusal) and 7/7 admin as a
demo owner (`/admin/delivery` in miles with each hub's one distance at its old
radius and fee; 20 orders selected on `/admin/orders`, 15 labels and 5
skipped with their reason, a 15-page 4 × 6 PDF, no door codes; nothing written
— every other write was blocked in the browser).

`manual-20261212-0550` is the rollback: it reads the pre-L1 radius and fee,
which the migration left in place and every L1 save keeps as a mirror (the
distance tiers and unit stay stored and come back with L1). `0554`, `1900`,
`1855`, `1846`, `1621`, `1606` and `0623` are still on the droplet. No release
removed.

Before that, production ran `manual-20261212-0550` (2026-12-12, switched
06:03 UTC), backend (and `mcp`) `6519192` and merchant-fe `2f3f4c4` —
StoreBaze Shipping Phase 1: the DoorDash integration removed (it never went
live; no DoorDash data existed). Landing and control-panel alias-tagged from
`0554` after checking each running container uses that image, and not
recreated; Caddy untouched. Before the switch: the backend's order, inventory,
delivery, payment, tenant and Core suites (15) run inside the release image
against a private database, all passing; the release merchant-fe image on the
laptop against the live API (still the previous backend), 52/52 browser checks
on the four demo stores; the loaded images' ids on the droplet equal the
laptop's. The backend env file lost its commented-out DoorDash block (8 lines;
the 42 active keys unchanged; backup `.env.production.bak-20261212-doordash`,
mode 600). After: backend healthy in about 14 s (one 502 meanwhile), `mcp`
healthy with its 17 tools, demo stores up to date, merchant-fe healthy,
restarts 0, no log errors; storebaze.com 200, www 301, the API health 200,
control 307; the four demo titles; the Core endpoints; the Core test alert
delivered to both addresses; 56/56 browser checks on the live demo stores
(home, a product page, add to cart, checkout — pickup hubs, cash, a delivery
quote, Place Order answered by the demo refusal — and the delivery settings
exactly `{ success, data }`); the old DoorDash routes gone. Then the database
clean-up (`scripts/removeDoorDashFields.js`, in the image): the three
collections it touches backed up first on the droplet
(`/root/backups/doordash-cleanup-20261212/`, root only), dry run, `--apply`
(135 orders, 5 stores, 4 delivery settings — empty defaults only), the result
compared with the backup document by document (none changed beyond the removed
fields); the browser checks again, 56/56.

`manual-20261205-0554` was the rollback: it reads the removed fields as their
defaults, so the clean-up needs no undoing, and the env file differs only by
commented-out lines. `1900`, `1855`, `1846`, `1621`, `1606` and `0623` were
still on the droplet (0623 on the owner's instruction until the live Stripe
test passes). No release removed.

Before that, production ran `manual-20261205-0554` (2026-12-05, switched
05:56 UTC), landing only: `b7936f0` — Gemini removed from "Connect your AI
app." (it does not connect to production yet): only the ChatGPT and Claude
marks remain above the heading, and the "ChatGPT and Claude" label beside them
is removed; steps, the connector address and its copy button unchanged.
Backend (and `mcp`), merchant-fe and control-panel alias-tagged from `1900`
after checking each running container uses that image, and not recreated;
Caddy untouched. Checked before the switch: the release image on the laptop at
1440/1280/1024/768/390/360/320 px (no Gemini, no label, no horizontal overflow,
no page errors, the copy button at each); the loaded image's id on the droplet
equals the laptop's. After: landing healthy in 7 s, restarts 0, no log errors;
storebaze.com 200, www 301, the API health 200, control 307; the same checks on
the live site; the other containers' start times unchanged.

Before that, production ran `manual-20261204-1900` (2026-12-04, switched
19:01 UTC), landing only: `049bd2b` — the three AI app marks above "Connect
your AI app." on the same white tile (Gemini no longer faded or dashed) and the
"Gemini coming soon" line removed; the "ChatGPT and Claude" label and the
connection steps unchanged. Backend (and `mcp`), merchant-fe and control-panel
alias-tagged from `1855` after checking each running container uses that
image, and not recreated; Caddy untouched. Checked before the switch: the
release image on the laptop at 1440/1280/1024/768/390/360/320 px (no
horizontal overflow, no page errors, the copy button at each); the loaded
image's id on the droplet equals the laptop's. After: landing healthy in 7 s,
restarts 0, no log errors; storebaze.com 200, www 301, the API health 200,
control 307; the same seven widths and copy button on the live site; the other
containers' start times unchanged.

`manual-20261204-1855` was the rollback. `1846`, `1621`, `1606` and `0623` were
still on the droplet (0623 on the owner's instruction until the live Stripe
test passes; a rollback to it leaves landing on `049bd2b`, as described
below). No release removed.

Before that, production ran `manual-20261204-1855` (2026-12-04, switched
18:56 UTC), landing only: `0e5cf04` — the ChatGPT, Claude and Gemini marks
above "Connect your AI app." in the StoreBaze Core section, labelled "ChatGPT
and Claude" / "Gemini coming soon" (Gemini does not connect yet: the backend's
client allowlist admits Claude and ChatGPT only); layout, steps, the connector
address and its copy button unchanged. Backend (and `mcp`), merchant-fe and
control-panel alias-tagged from `1846` after checking each running container
uses that image, and not recreated; Caddy untouched. Checked before the
switch: the release image on the laptop at 1440/1280/1024/768/390/360/320 px
(no horizontal overflow, no page errors); the loaded image's id on the droplet
equals the laptop's. After: landing healthy in 6 s, restarts 0, no log errors;
storebaze.com 200, www 301 (to the apex at Cloudflare), the API health 200,
control 307; the card on the live site at the same seven widths, and its copy
button putting the connector address on the clipboard at each; the other
containers' start times unchanged.

`manual-20261204-1846` was the rollback. `1621`, `1606` and `0623` were still on
the droplet (0623 on the owner's instruction until the live Stripe test
passes); what a rollback to `0623` does to landing is as described below, with
landing staying on `0e5cf04`. No release removed.

Before that, production ran `manual-20261204-1846` (2026-12-04, switched
18:48 UTC), landing only: `bb154c1` — the demo stores section's description
reworded so it no longer states how many themes there are ("Explore our
themes through live demo stores. …"); nothing else changed. Backend (and
`mcp`), merchant-fe and control-panel alias-tagged from `1621` after checking
each running container uses that image, and not recreated; Caddy untouched.
Checked before the switch: the release image on the laptop serves the new text
and not the old, at 1280 and 390 px with no horizontal overflow; the loaded
image's id on the droplet equals the laptop's. After: landing healthy in 7 s,
restarts 0, no log errors; storebaze.com 200, www 301 (to the apex at
Cloudflare), the API health 200, control 307; the new text on the live site at
1280 and 390 px; the other containers' start times unchanged.

`manual-20261204-1621` was the rollback. `manual-20261204-1606` and
`manual-20261204-0623` are still kept (0623 on the owner's instruction until
the live Stripe test passes — see below); removing `1606` would free nothing,
as each of its images is also tagged `1621` or `0623`. Rolling back to `0623`
by switching `IMAGE_TAG` and recreating the backend and merchant-fe leaves
landing on `bb154c1`; a later full `docker compose up -d` would put landing
back to `a9625da` (sign-up buttons hidden, the old description) — tag landing
`bb154c1` as `0623` first if that matters. No release removed.

Before that, production ran `manual-20261204-1621` (2026-12-04, switched
16:22 UTC), landing only: `2312069` — the sign-up buttons hidden since
2026-11-05 shown again in the header (desktop and phone) and on both pricing
cards (Launch and Scale, `/signup?plan=…&country=CA|US`); the closing call to
action's and the hero's stay hidden. Backend (and `mcp`), merchant-fe and
control-panel alias-tagged from `1606` after checking each running container
uses that image, and not recreated; Caddy untouched. Checked before the
switch: the release image on the laptop — the header button at 320–1440 px on
the home page, /features and /compare, the four pricing links, and each link
clicked through to the sign-up page with the right plan's steps (no form
submitted, every non-GET request blocked). After: storebaze.com answered on
the second try, landing healthy, restarts 0, no log errors; the same checks on
the live site passed; the other containers' start times unchanged.

`manual-20261204-1606` was the rollback. **`manual-20261204-0623` is kept as
well, on the owner's instruction, until the live Stripe test passes**: it is
the way back to Stripe test mode (its merchant-fe image is the one built with
the test publishable key; with the env-file backups, STRIPE-LIVE-MIGRATION §12
in the docs repository). Its other three tags point at images `1606` also
uses. Rolling back to it by switching `IMAGE_TAG` and recreating the backend
and merchant-fe leaves landing on `2312069`; a later `docker compose up -d`
would also put landing back to `a9625da` (sign-up buttons hidden) — tag
landing `2312069` as `0623` first if that matters. No release removed.

Before that, production ran `manual-20261204-1606` (2026-12-04, switched
16:07 UTC): **Stripe live mode**, no code change. merchant-fe rebuilt from the
commit it already ran (`fb10136`), because the Stripe publishable key is one of
its build values (§11.4). The bundle check found the live key and no test key.
The backend was recreated on the same image (`e3c7bfe`, alias-tagged) to load
its new env file, and `scripts/syncPlansToStripe.js` was run in it, twice: the
first run created the paid plan and the add-on in Stripe, and the second created
nothing. `mcp`, landing, control-panel and Caddy were alias-tagged and not
recreated. Before the switch, the backend and merchant-fe env files were backed
up (`.env.production.bak-20261204-stripe-test`) and their new values checked by
name, prefix and length only. Checked after the switch:
- no test key in any env file, running container or the served bundle;
- the webhook routes refuse events signed with the previous secrets;
- API healthy in 3 s, merchant-fe healthy in 7 s;
- §11.7 hosts (`www` redirects to the apex at Cloudflare), the four demo stores and
  the Core endpoints as expected; restarts 0; no log errors.

`manual-20261204-0623` was the rollback; rolling back also needs the two
env-file backups restored. Live objects created meanwhile stay in Stripe.
`0104` removed (§11.8).

Before that, production ran `manual-20261204-0623` (2026-12-04, switched
06:25 UTC), backend (and `mcp`), landing and Caddy: landing `a9625da` — the
Terms and Privacy Policy dated December 4, 2026 with STOREBAZE INC.'s
corporation number and registered office; backend `e3c7bfe` — legal versions
`2026-12-04`, a purged account's email log now expires 90 days after sending
(a new TTL index on `emaillogs`, built at startup), and the Billing plan-change
preview moved to Stripe's current invoice-preview call; Caddy recreated once
for log rotation (`docker-compose.yml` `11c1417`: json-file 10 MB × 5, like the
app services). merchant-fe and control-panel alias-tagged from `0104` after
checking each running container uses that image, and not recreated. Caddy:
before the recreate, the Caddyfile on disk was validated in a throwaway
container and its adapted config compared with the running one (equal after
normalising the JSON); after it, the running config is the same, the
certificates came from the `caddy_data` volume (no new ACME order), and every
host answered within a second. Checked after the switch: API healthy in 4 s,
`mcp` healthy (17 tools), the TTL index present, the running backend reports
the `2026-12-04` legal versions, the new pages served (Cloudflare does not
cache them), §11.7 hosts, the four demo stores and the Core endpoints as
expected, restarts 0, no log errors. The backend env file also changed that
day (06:18 UTC, applied by recreating the backend on `0104`).
`manual-20261204-0104` was the rollback; `0019` removed (§11.8).

Before that, production ran `manual-20261204-0104` (2026-12-04, switched
01:06 UTC), backend (and `mcp`) and landing, for the official launch:
landing `3c0f20a` — StoreBaze Inc. in the footer, the Terms and Privacy Policy
revised for StoreBaze Inc. and StoreBaze Core (version `2026-12-03`, still
pending counsel review), and StoreBaze Core presented on the home page,
/features and the FAQ; backend `80f8a31` — the legal versions bumped with
them, platform emails signed "StoreBaze Inc.", and
`scripts/createFirstSuperAdmin.js`, which creates the platform's first
control-panel operator on a new or reset database and emails its temporary
password to the operator (run once after this release; delivered). merchant-fe
and control-panel alias-tagged from `0019` after checking each running
container uses that image, and not recreated. Checked before the switch: the
backend image holds the script and the new versions; the landing image served
the new pages locally. After: API healthy after one 502, `mcp` healthy (17
tools), demo stores up to date (4), the new pages live with no horizontal
overflow at 390/1024/1440 px, §11.7 restarts 0, no log errors, Caddy
untouched. `manual-20261204-0019` is the rollback; `2302` removed (§11.8).

Before that, production ran `manual-20261204-0019` (2026-12-04, switched
00:21 UTC), merchant-fe only: `fb10136` — the libraries behind the
`/admin/sales` orders exports updated for security (the PDF library to its
next major; the spreadsheet library from its publisher's own distribution —
details in the private docs repository). Backend, landing and control-panel
alias-tagged from `2302` and not recreated; the storefront answered 2 s after
the recreate, healthy. Checked before the switch: both exports in a browser,
signed in as demo-organic's owner against the production API, with the
production image and the new one side by side — the same 2-page PDF (identical
apart from the producer, dates and document id) and the same spreadsheet (both
sheets, 31 orders, every part identical). Checked after: both exports on the
deployed admin, giving the same files; §11.7 (the hosts, the four demo stores
with their own titles, the Core hosts), healthy ×6, restarts 0, no log errors.
`manual-20261203-2302` is the rollback; `2253` removed (§11.8).

Before that, production ran `manual-20261203-2302` (2026-12-03, switched
23:07 UTC): merchant-fe `2a60da9`, landing `f6bef51` and control-panel
`b743ab2` rebuilt, backend alias-tagged from `2253` and not recreated. Two
changes in each of the three Next.js apps:
- **Health probe fixed** — `HOSTNAME=0.0.0.0` in the runner image. Docker sets
  `HOSTNAME` to the container's name and Next's standalone server listens on
  it, so it listened only on the container's network address and the
  `HEALTHCHECK` on `127.0.0.1` never connected: the three containers always
  reported unhealthy. Merchant-fe's probe now fetches a static file
  (`/storebaze-favicon.svg`): its `/` would look the probe's host up as a
  custom domain through the backend every 30 s. All six containers now report
  healthy.
- **Dependency security upgrades**, `npm audit fix` without major versions
  (in the control panel, the unused `shadcn` CLI moved to dev dependencies).
  What was found and what remains is recorded in the private docs repository,
  not here.

All three answered 2 s after the recreate. Checked before the switch, the
three images with no `HOSTNAME` given: listening on `0.0.0.0`, each image's own
probe passing and Docker reporting healthy; landing and control-panel pages;
merchant-fe against the production API as demo-organic — home, `/products`,
`/about`, `/login`, next-auth's providers and CSRF token, and a sign-in as the
demo owner (session: owner, token) — 22/22; the orders PDF export, run in
Node. Checked after: healthy ×6, restarts 0, no log errors,
no backend request for the probe's host; §11.7 (the hosts, the four demo stores
with their own titles, the Core hosts); redirects identical to before the
switch; a sign-in as the demo owner on the deployed storefront; a browser pass
over 14 pages (the four demo stores, catalogue, a product, blog, cart, sign-in,
`/admin`, the landing home, sign-up and log-in, the control-panel login) with
every non-GET API request blocked: no console or page errors, no failed
requests. `manual-20261203-2253` is the rollback; `1904` removed (§11.8).

Before that, production ran `manual-20261203-2253` (2026-12-03, switched
22:55 UTC), landing only: `b37cbce` — the site icon is the StoreBaze mark on
a white rounded tile (`public/storebaze-favicon-tile.svg`, the 32/48/96/192 px
PNGs and `favicon.ico` rendered from it), because AI apps show storebaze.com's
favicon as StoreBaze's connector icon and the transparent mark's navy stripe
disappeared on a dark theme. `public/storebaze-favicon.svg`, the mark the
pages show, is unchanged. Backend, merchant-fe and control-panel alias-tagged
from `1904` after checking each container runs that exact image, and not
recreated. storebaze.com answered 2 s after the recreate. Checked before the
switch: the image on an isolated network (revision label, Node 24.23.0, the
home page and its icon links, every icon file byte-identical to the commit,
the header still on the transparent mark, `/signup`, `/login`,
`/connect/authorize` 200). Checked after: the same icon files live on
storebaze.com, §11.7 (the hosts, the four demo stores with their own titles,
the Core hosts), no landing log errors, restarts 0; backend, `mcp` and Caddy
untouched. `manual-20261203-1904` is the rollback; `1838` removed (§11.8).

Before that, production ran `manual-20261203-1904` (2026-12-03, switched
21:50 UTC), backend only: `87da2db` (also the `mcp` service). The change is
`eac72d5` — `mcp` is a reserved store subdomain in both lists (sign-up and the
control panel's store creation), because `mcp.storebaze.com` is the Core
gateway and a store there would be unreachable; `87da2db` only removes the
GitHub Actions workflow file. Merchant-fe, landing and control-panel
alias-tagged from `1838` after checking each container runs that exact image,
and not recreated. Backend answered `/api/health` 13 s after the switch, `mcp`
healthy at 16 s; demo stores up to date (none re-provisioned). Checked before
the switch: the image started on an isolated network (health, `mcp`, the
subdomain check refusing `mcp` and `MCP`); on the droplet the same image id,
linux/amd64, Node 24.23.0. Checked after: §11.7 — the public hosts, the four
demo stores with their own titles, the Core hosts, `coreAlertTest.js`
delivered to both alert addresses —, `check-subdomain/mcp` → reserved in
production (a free name still available), no backend or `mcp` log errors,
restarts 0, every Core switch on. `manual-20261203-1838` is the rollback;
`0905` removed (§11.8).

Before that, production ran `manual-20261203-1838` (2026-12-03, switched
18:41 UTC): StoreBaze Core **alert delivery monitoring**. Backend `8391174`
(also the `mcp` service) and control-panel `181cf5a` rebuilt; merchant-fe and
landing alias-tagged from `0905` after checking each container runs that exact
image, and not recreated. Why: that morning every Core alert email was
*accepted* by the email provider and none *delivered* — the first bounced, the
provider then suppressed the address, and StoreBaze counted acceptance as
success. Now each alert email is tracked until the provider's own status
settles it (the backend's minute check), and one that is not delivered is
reported (an error in the backend log, a critical `CORE_ALERT_NOT_DELIVERED`
event — the control panel's Events page now filters on family `CORE` — and an
alert emailed to the other alert addresses); `scripts/coreAlertTest.js` waits
for the real verdict. The backend env file gained a second, independent alert
address in `CORE_ALERT_EMAILS` (backed up first as `.bak-20261203b`). Backend
healthy 13 s after the switch, `mcp` 3 s later, demo stores up to date (none
re-provisioned); control panel serving 1 s after its recreate. Checked before
the switch: both images started on an isolated network (health, `mcp`, the
shipped `coreAlertTest.js` against a faked provider — delivered → exit 0,
suppressed → exit 1 with the event and the raised alert —, the control
panel's `/login` and its Events filter). Checked after: `coreAlertTest.js` in
production → **delivered to both alert addresses** (exit 0); a one-off run
adding the email provider's bounce test address → that one reported
`NOT DELIVERED (bounced)`, the event logged, the alert raised and its notice
**delivered to both real addresses** — settled by the backend's own minute
check —, then the test alert closed by hand; the control panel serving the
`CORE` filter; §11.7, the Core hosts, no log errors, restarts 0.
`manual-20261203-0905` is the rollback (same compose file and Caddyfile; the
second alert address stays harmless for it).

Before that, production ran `manual-20261203-0905` (2026-12-03, switched
09:31 UTC): **StoreBaze Core** (CORE-004). The four services rebuilt from
`main` after the Core branches were merged into it — backend `e7366f4`,
merchant-fe `4d1172c`, landing `35a29ab`, control-panel `f479045` — all on
Node.js 24.23.0. New: the `mcp` service (the backend image as
`node mcp-server.js`, its own env file, 384 MiB memory limit, a `/healthz`
healthcheck), the hosts `auth.storebaze.com` (the backend's OAuth routes
only) and `mcp.storebaze.com` (DNS-only records, served with the wildcard
certificate), json-file log rotation (10 MB × 5) on the five app services,
and two backend env keys (`CORE_ALERT_EMAILS`, `CORE_MCP_HEALTH_URL`). The
compose file, the Caddyfile and the backend env file were backed up beside
themselves as `*.bak-20261203` first. Order: backend + `mcp` (the backend
answered `/api/health` 14 s after the switch, `mcp` healthy 3 s later; demo
stores up to date at boot, none re-provisioned), then merchant-fe, landing
and control-panel together 30 s later — the backend and merchant-fe ship
together because the Page Builder's AI tab now calls
`/api/ai-sections/converse` — then Caddy **reloaded** (not restarted) with
the new Caddyfile (§11.11). Checked before the switch: each image started
once on an isolated network against a throwaway database (health, the
authorization server's metadata only at its host, the gateway's health,
protected-resource metadata and 401 without a token, the consent page, the
renamed AI route in the frontend bundle). Checked after: §11.7; both new
hosts' TLS and discovery documents; one complete AI-app connection on one
demo store, as its owner (consent, tokens, tools, a permission step-up,
refresh rotation, reuse detection, code replay, disconnect — removed
afterwards); every Core switch off and on against it (refused within 4 s,
back within 2 s); a test alert, a token-reuse alert and the gateway-down
alert (the `mcp` container stopped five minutes on purpose; alert after the
third failed check, "resolved" a minute after it was back); a browser pass
over the four demo stores and the public sites (81 pages, no errors); no
log errors, restarts 0, memory 49 % available at idle. GHCR had no image for
these commits (Actions still builds nothing). `manual-20261127-2030` is the
rollback (§11.8 — note the Caddy and `mcp` steps).

Before that, production ran `manual-20261127-2030` (2026-11-27 20:31 UTC),
control-panel only: `9317e93` — two maintenance commits on `main`, nothing
else. `a806bc3` builds the image on `node:24-alpine` (Node 20 reached end of
life on 2026-04-30) and `9317e93` moves Next.js from 16.4.3 to 16.4.6: Next's
build-time advisory check refuses to build 16.4.3, so before this no new
control-panel image could be built. The diff is the Dockerfile,
`package.json` and the lockfile. Backend, merchant-fe and landing were
alias-tagged from `0225` after checking each container runs that exact image,
and not recreated; Caddy, env files, uploads and the database were not
touched. Checked before the switch: `next build` of the commit on Node 24
(every route); the control panel in a real browser against the backend's
`main` on a throwaway local database — sign-in with password and emailed
code, then the dashboard, stores and a store, plans and a plan, create store,
revenue, events and impersonation logs (18 checks); the release image
(linux/amd64, the commit's revision label, Node v24.22.3, the API URL in the
bundle, `/login` 200). Checked after: the container runs the image with the
commit's label on Node v24.22.3, Next.js 16.4.6 ready, restarts 0;
`control.storebaze.com` `/` 307 → `/login` 200 with its title, and in a
browser (non-GET requests blocked, no sign-in) the login form, Next 16.4.6,
no console errors and no failed requests; storebaze.com 200, www 301, api
`/health` 200, the four demo stores with their own titles and `api 200`.
Build 31 s, transfer 10 s. GHCR had no image for the commit (Actions still
builds nothing). `manual-20261127-0225` is the rollback.

Before that, production ran `manual-20261127-0225` (2026-11-27 02:31 UTC):
landing `4554e67` (Next.js 16.4.6, the support email address, the home page
and the sign-up and log-in redesign, the header logo scrolling to the top)
and merchant-fe `e9f5e9d` (the admin's phone tab bar); backend and
control-panel alias-tagged from `1817`.

Between 2026-11-13 and 2026-11-22, seven releases, recorded here afterwards
from the notes kept at the time and the image labels still on the droplet:
`0957` merchant-fe `5440b25` (the admin loader's CSS ships with the page, so a
refresh no longer flashes the mark); `1707` backend `9045c94` (emails show
Canadian amounts as CA$) with merchant-fe `4046aa5` (the CA$ formatter,
Next.js 16.4.6); `1608` merchant-fe `13d5d5b` (the admin redesign); `1617`
merchant-fe `a5aac5a` (Inventory's single loader); `1732` backend `467608c`
with merchant-fe `27b05c5` (storefront customers' Continue with Google);
`1810` merchant-fe `106afa0` (the dashboard setup checklist) and `1817`
backend `592ac7a` with merchant-fe `869b9fb` (each setup step says what it is
for). Each recreated only the services it rebuilt; health and the demo
stores were checked after each.

Before that, production ran `manual-20261108-1725` (2026-11-08 17:28 UTC),
backend only: `3a5c700` — the Page Builder's AI agent is given the store's
page Background (white included) and told to leave text colours to the theme
on it; the onboarding AI's instructions no longer say the shop and checkout
pages are light (its light-page rule itself is unchanged). Merchant-fe,
landing and control-panel were alias-tagged from `0725` after checking each
container runs that exact image, and not recreated. The backend answered
`/api/health` 14 s after it was recreated (one 502 meanwhile); at boot it
refreshed the theme records as usual, created no plans or add-ons and
reported the four demo stores up to date (none re-provisioned). Caddy, env
files, uploads and the database were not touched; no migration. Checked
before the switch: the five AI prompt and critic smokes (451 checks, offline)
inside the release image. Checked after: storebaze.com 200, www 301, api
`/health` 200, control 307; the four demo stores with their own titles and
`api 200`, an unknown store `404`; the Page Builder agent endpoint refuses a
request without a sign-in (401; no AI call was made). The running backend
has the release image's id and the commit's revision label, restarts 0, no
errors. GHCR had no image for the commit (Actions still builds nothing).
`manual-20261108-0725` is the rollback.

Before that, production ran `manual-20261108-0725` (2026-11-08 07:30 UTC),
backend and merchant-fe together. Backend `c340238` (with `bccd094`): journal
drafts are readable only by staff who manage the journal; password-reset code
checks are limited per reset and by failed checks per address instead of per
address alone; sign-in and sign-up answer the same whether or not an account
exists. Merchant-fe `ac4ac98` (with `8e79ba6`, `646a702`): every customer page
follows the store's page Background at WCAG AA, Page Builder bands keep their
text readable on their own fill, the cart follows its account across sign-in
and sign-out, real account-dashboard figures, accessible checkout fields,
neutral default legal pages. Landing and control-panel were alias-tagged from
`2234` after checking each container runs that exact image, and not recreated.
The backend was recreated first and answered `/api/health` 13 s later (one 502
meanwhile); at boot it refreshed the theme records as usual, created no plans
or add-ons and reported the four demo stores up to date (none re-provisioned).
Merchant-fe was recreated next and served again 2 s later. Caddy, env files,
uploads and the database were not touched; no migration. Checked before the
switch: the new merchant-fe image, run locally against the live API with every
write blocked, rendered nine pages of each demo store. Checked after:
storebaze.com 200, www 301, api `/health` 200, control 307; the four demo
stores with their own titles and `api 200`, an unknown store `404`; the
journal API returns published articles only, whatever it is asked; in a
browser with every API write blocked, home, about, shop, a product, journal,
sign-in, register, returns, checkout and the account page of the four demo
stores (1280 px, two of them also 390 px) with no page errors, no failed
requests and no horizontal overflow, and `/admin` routes loading to sign-in
(not signed in: sign-in writes the user's last-login time). Restarts 0, no
backend errors. GHCR had no image for either commit (Actions still builds
nothing). `manual-20261106-2234` is the rollback.

Before that, production ran `manual-20261106-2234` (2026-11-06 22:37 UTC),
merchant-fe only: `5bdd076` (with `628712d`) — the shop (`/products`) and
journal (`/blog`) pages of all four themes take the store's page Background
from Appearance, their text at WCAG AA on it and on each theme's own canvas
(the themes' faint greys and browns darkened just enough; Organic's "New Item
Alert" and "Out of Stock" badges readable), and dark filled buttons outlined
on a dark Background. Backend, landing and control-panel were alias-tagged
from `0842` after checking each container runs that exact image, and not
recreated; only `merchant-fe` was, and the storefront answered again 2 s
later. Caddy, env files, uploads and the database were not touched. Checked
before the switch: the new image, run locally against the live API, rendered
the four demo stores' shop and journal with their saved Backgrounds. Checked
after, on the live sites: storebaze.com 200, www 301, api `/health` 200,
control 307; the four demo stores with their own titles and `api 200`, an
unknown store `404`; in a browser, `/products` and `/blog` of the four
demo stores at 1280 and 390 px painting their saved Background, no text
under AA, no horizontal overflow, no page errors, no failed requests;
category filter, price sort, product and article links, the phone filter
drawer and pagination (shown by a browser-only page-config rewrite) working,
every API write blocked in the browser; `/admin` routes loading to sign-in
(not signed in: sign-in writes the user's last-login time). Restarts 0, no
backend errors. GHCR had no image for `5bdd076` (Actions still builds
nothing). `manual-20261105-0842` is the rollback.

Before that, production ran `manual-20261105-0842` (2026-11-05), landing only:
`5850cae` also hides the hero's "Start for free" (a third flag in
`lib/landingCtas.js`); "Explore Demo Stores" and the rest of the hero
unchanged. Same procedure as `0831` below: the other three alias-tagged from
`0831` after checking each container runs that exact image; only `landing`
recreated. Checked on the live site from 320 to 1440 px: no sign-up button
left on the home page, no overflow, no page errors; `/signup` and `/login` 200.
`manual-20261105-0831` is the rollback.

Before that, production ran `manual-20261105-0831` (2026-11-05), landing only:
`4c91b02` hides, at the owner's request and for now, the "Start building for
free" buttons (header, closing section, Launch pricing card) and "Choose
Scale" (flags in the landing's `lib/landingCtas.js`); prices, plan details,
`/signup` and `/login` unchanged. Backend, merchant-fe and control-panel were
alias-tagged from `0306` after checking each container runs that exact image,
and not recreated; only `landing` was. Checked on the live site from 320 to
1440 px on `/`, `/features` and `/compare`: neither label shown, header items
fit, pricing cards intact, no horizontal overflow, no page errors; `/signup`
and `/login` 200; api `/health` 200. `manual-20261031-0306` is the rollback.

Before that, production ran `manual-20261031-0306` (2026-10-31), landing only:
`1d82190`, which also ships `90451d9` and `7913401` (committed after `4339aa2`,
not deployed until now) — favicons Google can show and `/favicon.ico`, the
brand in the home page title, the `/compare` page with its FAQ entry, footer
link and sitemap entry, and under the feature grid a two-column block,
"Everything works together.", beside the feature-grid illustration. Backend,
merchant-fe and control-panel were alias-tagged from `1936` after checking
each container runs that exact image, and not recreated; only `landing` was,
and storebaze.com answered again within a second. Caddy, env files, uploads
and the database were not touched. Checked on the live site: storebaze.com,
`/features`, `/compare`, `/signup`, `/login`, `/terms`, `/favicon.ico`,
sitemap.xml and robots.txt 200, www 301, api `/health` 200, control 307; the
four demo stores with their own titles and `api 200`; the illustration served
byte for byte as committed and as optimized WebP; the home page in a browser
from 320 to 1440 px (no horizontal overflow, no page errors); landing restarts
0, no backend errors. `manual-20261030-1936` stays as the rollback.

Before that, production ran `IMAGE_TAG=manual-20261030-1936` (2026-10-30), a dependency
security release of the three Next.js apps: Next.js 16.4.3 (merchant-fe from
16.0.3, landing and control-panel from 16.2.3), React / React DOM 19.2.9 and,
with them, sharp 0.35.5 — the patched versions for the published Next.js
advisories, including the critical remote-code-execution ones. No application
code changed. The backend was alias-tagged from `1902` after checking its
container runs that exact image, and not recreated; only `merchant-fe`,
`landing` and `control-panel` were, and each answered again within 3 s. Caddy,
env files, uploads and the database were not touched. Checked before the
switch: each image runs Next.js 16.4.3 and loads sharp's musl binary; the new
merchant-fe image, run locally against the live API, rendered the four demo
stores like production; landing and control-panel pages pixel-identical to
production. Checked after: the four demo stores (api 200, home, products,
about, FAQ and contact pages, screenshots identical to before), the admin of
two demo stores signed in as their owners with every write request blocked in
the browser (dashboard, orders, products, sales, inventory, pages, Page
Builder, appearance, email, settings, billing — no page errors), the landing's
pages and optimized images, and the control-panel login. `manual-20261030-1902`
stays as the rollback.

Before that, production ran `IMAGE_TAG=manual-20261030-1902` (2026-10-30), landing only:
`67f2612` (robots.txt and sitemap.xml from the app, canonical URLs, link-preview
cards, the home page's JSON-LD, a `/features` page, noindex on the sign-up steps
after `/signup`, and the new positioning copy). Backend, merchant-fe and
control-panel were alias-tagged from `1824` after checking each container runs
that exact image, and not recreated; only `landing` was, and storebaze.com
answered again 2 s later. Caddy, env files, uploads and the database were not
touched. Checked on the live site: robots.txt (Cloudflare prepends its managed
comment block; the app's directives follow), sitemap.xml 200, titles,
canonicals, share image and JSON-LD on the public pages, `X-Robots-Tag: noindex`
on `/signup/store` and not on `/signup`, api `/health` 200 and the four demo
stores with their own titles. `manual-20261030-1824` stays as the rollback.

Before that, production ran `IMAGE_TAG=manual-20261030-1824` (2026-10-30). Rebuilt and
recreated, backend first: the backend (`7886c5b`: a new store's business
address starts in its billing country, still the merchant's to edit and never
copied back into billing) and the landing (`2428e0a`: the StoreBaze mark beside
the wordmark on sign-up, log-in and every onboarding step; pointer, hover and
focus states on their buttons; the Payment step's country field reads "Country
of business registration"). Merchant-fe and control-panel were alias-tagged
from `0650` and not recreated (their containers still list the `0635` / `0206`
tags — same images). The backend answered `/health` 14 s after it was
recreated; at boot plans and add-ons created nothing and the demo stores
reported `provisioned: 0, up-to-date: 4`. The landing served again 2 s after
its recreate. Caddy, env files, uploads and the database were not touched; no
data was migrated (existing stores keep their address). Checked on the live
sites: storebaze.com, www, api `/health` 200, control 307; the four demo stores
with their own titles and `api 200`, an unknown store `404`; `/signup` and
`/login` showing the mark and the Google button (providers report Google on,
Apple off); restarts 0, no backend errors. `manual-20261030-0650` stays as the
rollback. `manual-20261030-0206` is still on the droplet: its removal (§11.8)
waits for the owner.

Before that, production ran `IMAGE_TAG=manual-20261030-0650` (2026-10-30), the Nodeon
release, deployed in two steps. `manual-20261030-0635` rebuilt the backend
(`4a5753a`: the Nodeon demo as a premium audio store, with a new hero
photograph) and merchant-fe (`de5bb61`: the Tech theme's product card and
footer, and the Page Builder fixes that went with it) and recreated only those
two; at boot the backend re-provisioned demo-tech alone (`provisioned: 1,
up-to-date: 3` — the other demo stores untouched). `manual-20261030-0650` then
rebuilt and recreated only the landing (`37deb89`: the Tech theme's hero and
showcase shots re-captured from the live store). At the owner's request the
backend env file gained two empty lines, `GOOGLE_CLIENT_ID=` and
`GOOGLE_CLIENT_SECRET=`, for the owner to fill in (backed up first; nothing else
in it changed; no Apple variables) — Google sign-in stays hidden while either
is empty, and needs the backend recreated once both are set (§11.6 step 3,
backend only). Control-panel, Caddy, uploads and the rest of the database were
not touched. Checked on the live sites: the new hero served byte for byte and
shown on demo-tech with the audio collection, the other three demo stores
unchanged, the three Tech shots on storebaze.com byte for byte in the hero's
frames and the showcase card, both Google variables present and empty in the
running backend, restarts 0, no backend errors. `manual-20261030-0206` stays as
the rollback (rolling the backend back re-provisions demo-tech as the earlier
store at its next boot); the `0635` tags and `manual-20261029-2105` were removed.

Before that, production ran `manual-20261030-0206` (2026-10-30), the StoreBaze
favicon release: merchant-fe `9f215e2` (the `/admin` loader's mark), landing
`0a521bc` (favicon + the mark beside the navbar wordmark) and control-panel
`5720f82` (favicon) rebuilt; the backend (`f911a94`) alias-tagged and **not**
recreated — its container still lists the `2105` tag, same image. Only the
three frontends were recreated; Caddy, env files, uploads and the database
untouched. Checked on the live sites: the official SVG served byte for byte on
storebaze.com, control and a store host; the landing header from 320 to
1440 px (mark + unsqueezed wordmark, nothing overlapped); the control panel's
head icons and no `favicon.ico`; a demo storefront keeping its own favicon; the
`/admin` loader showing the new mark (a demo owner, browser writes blocked).
`manual-20261029-2105` stays as the rollback; `manual-20261021-0857` was removed.

Before that, production ran `manual-20261029-2105` (2026-10-29): all four
services rebuilt from `origin/main` (backend `f911a94`, merchant-fe `e1d05f0`,
landing `7a17b69`, control-panel `18256ad` — the first control-panel image not
built by CI), on a production database the owner had reset beforehand. The
backend's first boot created the four themes, the Launch and Scale plans (from
`scripts/seedPlans.js`, already in the per-currency fee shape — so
`scripts/applyFreeLaunchPricing.js` was **not** run), the Email Pack add-on and
the four demo stores. (`manual-20261021-0809` was removed then; `0857` on
2026-10-30.) **Rollback caveat:** the plans
created by this release store `transactionFeeFixed` per currency; the
`0857` backend (`b2b8327`) expects a single number, so rolling the backend back
needs the plan records rewritten first — roll forward instead where possible.

Before that, production ran `manual-20261021-0857` (checked 2026-10-21), a
landing-only release: landing `ecd8236` was built for it. Backend (`b2b8327`),
merchant-fe (`cf5345a`) and control-panel (the CI image) were not rebuilt —
the images they run carry the release tag as an alias (§11.6 step 2) — and
only the `landing` container was recreated. `manual-20261021-0809` stays on the
droplet as the landing rollback (§11.8), so the droplet holds two manual
releases. The five releases before them have been removed;
`manual-20261014-1449` was removed on 2026-10-21 once `manual-20261021-0809`
was healthy.

**The 2026-10-29 release — what was checked.** §11.4–§11.7 as written: the
four `linux/amd64` builds of `origin/main` (backend 27 s, merchant-fe 53 s,
landing 12 s, control-panel 33 s), the same image ids on the laptop and the
droplet, the merchant-fe bundle carrying the API URL and the Stripe key, the
backend healthy within seconds of being recreated (restarts 0), then the three
frontends; Caddy, env files and uploads untouched. storebaze.com, www,
api `/health` 200, control 307 → `/login`; the four demo storefronts with their
own titles and `api 200`; an unknown store `404`. Read-only checks: the plans as
Billing serves them (Launch free, 1.5% + CA$0.45 / US$0.30, 250 products,
900K AI credits for 30 days, 1,500 emails; Scale CA$99 / US$79, 0%, 5,000,
1.5M monthly, 10,000), a demo owner's admin (dashboard, Billing, Settings) with
every browser write blocked, the landing's pricing and Terms copy, the sign-up
and login pages. Stripe stays in test mode; Google / Apple sign-in are not
configured in production (sign-up offers email only).

**The 2026-10-21 releases — what was checked.**

- `manual-20261021-0809` — backend, merchant-fe and landing rebuilt. §11.4–§11.7
  as written: `linux/amd64` builds of `origin/main`, the same image ids on the
  laptop and the droplet, the backend healthy 14 s after it was recreated (one
  502 meanwhile), the frontends serving 4 s after theirs, the demo stores
  reported up to date at boot (none re-provisioned), Caddy, env files and
  uploads untouched. Instead of the browser walk-through in §11.7: storefront
  pages over HTTP and the admin API read as two demo-store owners. Not checked:
  the Page Builder in a browser, the control-panel login (no platform user
  exists yet), card payments.
- `manual-20261021-0857` — landing only. Only `landing` was recreated;
  storebaze.com answered again 1.3 s later (one 502). On the deployed site, in
  Chrome and WebKit phone emulation from 320 to 1440 px: no horizontal page
  overflow, the demo-store row and its links, the hero theme previews, the
  CTAs, the mobile menu and reduced motion. Backend, merchant-fe, control-panel
  and Caddy kept running untouched.
- Known limitation: Stripe runs in test mode; live-mode payment setup is part
  of the launch checklist.

**What the droplet keeps** (since 2026-12-03 — the current and the previous
release, nothing else; checked on 2027-01-01):

| On the droplet | What it is | Why it stays |
|---|---|---|
| `…:manual-20270101-0403`, all four services | the current release | production runs it |
| `…:manual-20270101-0352`, all four services | the previous release (three of them the same images) | the rollback (§11.8) |
| `storebaze-caddy:local` | Caddy, built on the droplet | Caddy runs it |
| one folder in `/root/backups/` | the whole database on the evening of 2026-12-31, with its tool and a README | the recovery backup; holds customer data, root only |

Removed on 2026-12-03: the releases `2030` … `1608` and the CI-built `:latest`
images (Oct 1 — older than the 2026-10-09 database reset, never a safe
rollback), the pre-Core compose / Caddyfile / env backups (the releases they
belonged to are gone; the compose file and Caddyfile are in this repo's
history), and an orphaned polling loop left by a 2026-10-30 deploy check.
Images went from 7.4 GB to 2.0 GB. After `1904` was healthy, `0905` was
removed the same way (§11.8), `1838` after `2253`, `1904` after `2302`, `2253` after `0019`, and `2302` after `0104`.

### 11.1 Why this exists

> Historical (2026-10-09): why the manual path began. The workflows it
> describes were removed on 2026-12-03.

The GitHub account is billing-locked, so the `build-and-push.yml` workflows do
not run. `git push` still works, but no image is built, so GHCR's `:latest`
stays at the last image Actions produced and `docker compose pull` keeps
returning it. State on 2026-10-09:

| Service | Last commit CI built (= GHCR `:latest`) | Built (UTC) | Commits on `main` since |
|---|---|---|---|
| backend | `23993d2` | 2026-10-01 00:39 | 32 |
| merchant-fe | `91554eb` | 2026-10-01 00:40 | 35 |
| landing | `d67c46f` | 2026-09-26 17:43 | 4 |
| control-panel | `d723576` | 2026-09-17 00:53 | 0 — already current |

Checked again on 2026-10-13 and 2026-10-14: GHCR `:latest` is still these four
images (no image exists for the commits deployed on 2026-10-14), and the
`:latest` copies on the droplet have the same digests. On 2026-10-21 GHCR still
had no image for the commits deployed that day, and the droplet's `:latest`
images still had the digests of these four commits' CI builds.

The fallback replaces **only** the "Actions builds the image and pushes it to
GHCR" step. The Dockerfiles, build args, image names, compose file,
`IMAGE_TAG` pin (§5.2), env files and Caddy are all used unchanged.

```
normal:    git push ─► Actions build ─► GHCR ─► docker compose pull ─► docker compose up -d
fallback:  git push ─► laptop build  ─► docker save | ssh | docker load ─► docker compose up -d
```

### 11.2 The method, and why this one

Build each changed service **on the laptop**, from the exact commit on
`origin/main`, for `linux/amd64`, with that service's own Dockerfile. Stream
the image to the droplet with `docker save | ssh | docker load`. Give all four
services one release tag and pin `IMAGE_TAG` to it.

Alternatives looked at and not used:

- **Building on the droplet.** It has 2 vCPU and 2 GB RAM (not the 4 GB of
  §3.2) and the running containers have no memory limits, so a `next build`
  there competes with production for memory. The service repos are private and
  the droplet has no GitHub credentials, so it would also need a new secret.
- **Pushing to GHCR by hand.** Needs a write-scoped token, and whether a
  billing-locked account accepts package pushes is unknown (not tested —
  nothing was pushed). It still needs the same laptop build.
- **Re-tagging a manual build as `:latest`.** The next `docker compose pull`
  would silently put the stale GHCR image back. A separate release tag makes
  that pull fail loudly instead.

| Verified by inspection, 2026-10-09 | Proved by the first run, 2026-10-09 |
|---|---|
| GHCR `:latest` is the same digest as the commits in §11.1; newer commits have no image; pulls with the droplet's existing login still work | The emulated `linux/amd64` build on an Apple Silicon laptop (Docker Desktop 28.5) is quick: backend 13 s, landing 43 s, merchant-fe 106 s |
| The four `NEXT_PUBLIC_*` values in the droplet's merchant-fe env file are the ones baked into the image that was running (Stripe key compared by hash) | `docker save` → `docker load` is lossless: the image IDs on the droplet equal the laptop's; about 17 s per image |
| `/root/.env` holds `IMAGE_TAG`; with a release tag compose resolves all four service images to it and leaves `storebaze-caddy:local` alone (`config --images`) | The `IMAGE_TAG` switch and targeted `up -d` recreate exactly the named services; `--dry-run` shows the same list beforehand |
| No cron job, timer or watcher on the droplet pulls or restarts containers | Caddy is not restarted (same container, started in June); the API answered 4 s after the backend was recreated, the sites 4 s after the frontends |

### 11.3 Prerequisites

- Docker Desktop running on the laptop. On Apple Silicon: enable **Use Rosetta
  for x86_64/amd64 emulation** and give Docker at least 8 GB of memory — the
  images must be `linux/amd64`.
- Clones of the service repos side by side, with the commits to deploy
  **already pushed to `origin/main`**. Only commits on `origin/main` are built,
  so CI later rebuilds the same or newer code.
- SSH access to the droplet as `root`.
- No GitHub token is needed and nothing is pushed to GHCR.

Facts about production this procedure depends on (2026-10-09):

- There is no `/root/update.sh` on the droplet (§3.9 was never done). Deploys
  are run by hand from `/root/storebaze-deploy`.
- `/root/storebaze-deploy` is a checkout of this repo, brought level with
  `origin/main` on 2026-12-03 (`docker-compose.yml` and `Caddyfile` equal the
  repo's). To update it, `git pull` only when the Caddyfile does not change;
  a Caddyfile change goes through §11.11 (a pull would replace the file and
  leave Caddy reading the old one).
- `docker compose ps` shows all six containers healthy since
  `manual-20261203-2302` (Caddy has no healthcheck). Before it, the three
  Next.js containers always said `(unhealthy)`: Next's standalone server
  listened on the container's network address only (Docker's `HOSTNAME`) and
  the image `HEALTHCHECK` probes `127.0.0.1`; the images now set
  `HOSTNAME=0.0.0.0`. A release older than `2302` shows them unhealthy again.

### 11.4 Build (laptop — touches nothing in production)

Run from the directory that holds the service clones. The only contact with
the droplet is reading the public `NEXT_PUBLIC_*` build values.

```bash
prod() { ssh root@droplet "$@"; }      # your usual SSH command to the droplet
penv() { prod "grep -E '^$2=' /root/envs/$1/.env.production | head -1 | cut -d= -f2-"; }
O=ghcr.io/jonayedahmed
REL=manual-$(date -u +%Y%m%d-%H%M); echo "$REL"    # set ONCE per release; note it down

# build <repo> [extra docker args] — builds origin/main of <repo> as $O/<repo>:$REL
build() {
  local repo=$1; shift
  git -C "$repo" fetch origin || return 1
  local sha; sha=$(git -C "$repo" rev-parse origin/main) || return 1
  local ctx; ctx=$(mktemp -d) || return 1
  git -C "$repo" archive "$sha" | tar -x -C "$ctx" || return 1
  docker buildx build "$ctx" --platform linux/amd64 --provenance=false --sbom=false \
    --label "org.opencontainers.image.revision=$sha" -t "$O/$repo:$REL" --load "$@" || return 1
  rm -rf "$ctx"; echo "built $O/$repo:$REL from $sha"
}
```

`git archive` gives the build the same input as the Actions checkout: the
tracked files of one commit, no untracked or local files, submodules empty.
The revision label records which commit a container runs.

Build only the services that changed (`git log <last deployed>..origin/main`).
Backend and merchant-fe share hand-mirrored contracts: when both changed,
build and deploy both in the same release.

```bash
# --- backend: no build args (the same image also runs the `mcp` service) ------
build storebaze-merchant-mt-be

# --- merchant-fe: the four values next build inlines --------------------------
FE_BASE_URL=$(penv storebaze-merchant-mt-fe NEXT_PUBLIC_BASE_URL)
FE_DOMAIN=$(penv storebaze-merchant-mt-fe NEXT_PUBLIC_PLATFORM_DOMAIN)
FE_LANDING_PORT=$(penv storebaze-merchant-mt-fe NEXT_PUBLIC_LANDING_PORT)
FE_STRIPE_PK=$(penv storebaze-merchant-mt-fe NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY)
echo "$FE_BASE_URL | $FE_DOMAIN | port='$FE_LANDING_PORT' | stripe key ${FE_STRIPE_PK:0:8}… (${#FE_STRIPE_PK} chars)"
# STOP unless: https://api.storebaze.com | storebaze.com | port='' | a pk_ key of the usual length.
# An empty value here (for example a failed ssh) would build a broken frontend.

build storebaze-merchant-mt-fe \
  --build-arg NEXT_PUBLIC_BASE_URL="$FE_BASE_URL" \
  --build-arg NEXT_PUBLIC_PLATFORM_DOMAIN="$FE_DOMAIN" \
  --build-arg NEXT_PUBLIC_LANDING_PORT="$FE_LANDING_PORT" \
  --build-arg NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY="$FE_STRIPE_PK"

# both counts must be greater than 0 (the values really are in the bundle)
docker run --rm --platform linux/amd64 --entrypoint sh "$O/storebaze-merchant-mt-fe:$REL" -c \
  'echo "api url in $(grep -rlF "$0" /app/.next | wc -l) files, stripe key in $(grep -rlF "$1" /app/.next | wc -l) files"' \
  "$FE_BASE_URL" "$FE_STRIPE_PK"

# --- landing ------------------------------------------------------------------
L_API=$(penv storebaze-landing NEXT_PUBLIC_API_URL)
L_STORE=$(penv storebaze-landing NEXT_PUBLIC_STOREFRONT_BASE)
L_DOMAIN=$(penv storebaze-landing NEXT_PUBLIC_PLATFORM_DOMAIN)
echo "$L_API | $L_STORE | $L_DOMAIN"               # STOP unless all three are set
build storebaze-landing \
  --build-arg NEXT_PUBLIC_API_URL="$L_API" \
  --build-arg NEXT_PUBLIC_STOREFRONT_BASE="$L_STORE" \
  --build-arg NEXT_PUBLIC_PLATFORM_DOMAIN="$L_DOMAIN"

# --- control-panel (only when it has new commits) -----------------------------
C_BASE=$(penv control-panel NEXT_PUBLIC_BASE_URL)
C_NAME=$(penv control-panel NEXT_PUBLIC_PLATFORM_NAME)
echo "$C_BASE | $C_NAME"                           # STOP unless both are set
build control-panel \
  --build-arg NEXT_PUBLIC_BASE_URL="$C_BASE" \
  --build-arg NEXT_PUBLIC_PLATFORM_NAME="$C_NAME"
```

The build values come from the droplet's env files, not from §3.1 or the
templates: those files are what the running bundle was verified against. Never
copy an env file to the laptop and never read anything but `NEXT_PUBLIC_*`
keys this way — those are public (they ship in the browser bundle); the rest
of each file is secret.

Should the emulated build ever be too slow or crash, run the same `build` on
any x86-64 Linux machine with Docker and at least 4 GB of RAM (drop
`--platform`). **Not on the production droplet.**

### 11.5 Transfer (laptop → droplet image store; nothing restarts)

```bash
for r in storebaze-merchant-mt-be storebaze-merchant-mt-fe storebaze-landing; do   # what you built
  docker save "$O/$r:$REL" | gzip | prod 'gunzip | docker load' || break
done
```

A loaded image is inert until a container is created from it. An interrupted
transfer loads nothing.

### 11.6 Deploy (droplet) — only with explicit approval for this deploy

```bash
ssh root@droplet
cd /root/storebaze-deploy
O=ghcr.io/jonayedahmed
REL=manual-YYYYMMDD-HHMM                    # the value from §11.4
PREV=$(grep '^IMAGE_TAG=' /root/.env | cut -d= -f2); echo "rollback tag: $PREV"   # note it down
```

**1. Check what was loaded** — platform, commit, and that it executes here:

```bash
for r in storebaze-merchant-mt-be storebaze-merchant-mt-fe storebaze-landing; do   # what you built
  docker image inspect --format "$r {{.Os}}/{{.Architecture}} rev={{index .Config.Labels \"org.opencontainers.image.revision\"}}" $O/$r:$REL
  docker run --rm --network none --entrypoint node $O/$r:$REL --version
done
# STOP unless every line says linux/amd64, the commit you built, and a Node version follows.
```

**2. Complete the release tag.** `IMAGE_TAG` is shared by all four services
(§5.2), so every service you did *not* rebuild gets the release tag pointed at
the image it already runs:

```bash
docker tag $O/control-panel:$PREV $O/control-panel:$REL        # repeat per unchanged service

for r in storebaze-merchant-mt-be storebaze-merchant-mt-fe storebaze-landing control-panel; do
  docker image inspect $O/$r:$REL >/dev/null 2>&1 && echo "ok       $r" || echo "MISSING  $r"
done
# STOP on any MISSING.
```

**3. Switch the tag and recreate only what changed.** Backend first; the
frontends only once it answers.

```bash
sed -i "s/^IMAGE_TAG=.*/IMAGE_TAG=$REL/" /root/.env      # edit /root/.env itself, never the symlink
docker compose config --images                          # four ghcr images ending :$REL + storebaze-caddy:local

docker compose --dry-run up -d --no-deps --pull never backend mcp   # optional preview

docker compose up -d --no-deps --pull never backend mcp    # backend rebuilt → mcp too (same image)
for i in $(seq 1 40); do curl -fsS -m 5 https://api.storebaze.com/api/health && break; sleep 3; done; echo
docker inspect --format '{{.State.Health.Status}}' storebaze-mcp       # healthy (start period 20 s)
docker compose logs --tail 40 backend
docker compose logs --tail 5 mcp                          # mcp_listening, resource https://mcp.storebaze.com/mcp
# STOP and roll back (§11.8) if health never answers or the log shows a crash loop.

docker compose up -d --no-deps --pull never merchant-fe landing
```

The backend and merchant-fe share hand-mirrored contracts and the Page
Builder's AI route (`/api/ai-sections/converse`): when both changed, recreate
merchant-fe right after the backend answers. An admin tab opened before the
release keeps the old bundle until it is reloaded.

Each recreated container is unavailable for a few seconds and Caddy answers
502 for its hosts meanwhile — the same as a normal deploy. `--no-deps` plus
explicit service names keep Caddy and the unchanged services untouched;
`--pull never` keeps the registry out of it.

Always:

- `docker compose pull` fails with "not found" for the `manual-…` tag. That is
  the guard working, not a fault. Nothing changes.
- A plain `docker compose up -d` is safe, but restarts the unchanged app
  containers once (their image name changed, not their image).
- Never `docker compose down`, never `--build`, never name `caddy`, never
  `docker image prune -a` / `docker system prune` — they delete the previous
  release (the rollback) and can take Caddy's volumes.

### 11.7 Verify

On the droplet:

```bash
docker compose ps        # six containers Up; backend, mcp and the three Next ones (healthy) — see §11.3
for c in storebaze-backend storebaze-mcp storebaze-merchant-frontend storebaze-landing storebaze-control-panel; do
  docker inspect --format '{{.Name}} {{.Config.Image}} rev={{index .Config.Labels "org.opencontainers.image.revision"}} restarts={{.RestartCount}}' $c
done                     # rebuilt services: :$REL, the commit you built, restarts=0
docker inspect --format 'caddy started {{.State.StartedAt}}' storebaze-caddy    # unchanged — Caddy was not touched
docker compose logs --since 10m backend | grep -iE 'error|unhandled|crash' | tail
ls /root/uploads && du -sh /root/uploads                                         # still there
```

From anywhere:

```bash
# hosts that do not depend on a store
for u in https://storebaze.com/ https://www.storebaze.com/ https://api.storebaze.com/api/health \
         https://control.storebaze.com/; do
  printf '%-46s ' "$u"; curl -sS -o /dev/null -m 20 -w '%{http_code}\n' "$u"
done
# expect 200, 200, 200, 307 (to /login)

# storefronts — read the page, not the status
for s in demo-heavyform demo-pulptheory demo-roomtone demo-orvel; do
  printf '%-14s api %s  page: ' "$s" \
    "$(curl -sS -o /dev/null -m 20 -w '%{http_code}' -H "X-Store-Domain: $s" https://api.storebaze.com/api/site-settings)"
  curl -sS -m 20 "https://$s.storebaze.com/" | grep -oE '<title>[^<]*</title>|Store Not Found' | sort -u | tr '\n' ' '; echo
done
# expect "api 200" and the store's own <title> on every line — never "Store Not Found"
```

A storefront answers **200 even when its store does not exist** (it renders a
"Store Not Found" page titled "Online Store"), so a status code proves nothing
about a store. The API is the honest signal: an unknown store is
`404 STORE_NOT_FOUND`.

StoreBaze Core (since `manual-20261203-0905`):

```bash
curl -sS https://auth.storebaze.com/.well-known/oauth-authorization-server | grep -o '"issuer":"[^"]*"'   # https://auth.storebaze.com
curl -sS https://mcp.storebaze.com/.well-known/oauth-protected-resource/mcp | grep -o '"resource":"[^"]*"' # https://mcp.storebaze.com/mcp
curl -sS -o /dev/null -w '%{http_code}\n' -X POST https://mcp.storebaze.com/mcp            # 401 (no token)
curl -sS -o /dev/null -w '%{http_code}\n' https://auth.storebaze.com/api/health           # 404 (only /oauth/* and /.well-known/* there)
curl -sS -o /dev/null -w '%{http_code}\n' https://api.storebaze.com/.well-known/oauth-authorization-server   # 404
# on the droplet: one test alert to every CORE_ALERT_EMAILS address, waiting for the provider's
# delivery status — exit 0 only when every address got it (since manual-20261203-1838)
docker exec -w /app storebaze-backend node scripts/coreAlertTest.js "release check"
```

Then in a browser: a storefront page, a merchant login to `/admin`, the Page
Builder opening a page, and the control-panel login.

### 11.8 Rollback

The previous images are still in the droplet's image store under their own tag
— nothing in this procedure deletes or re-tags them — so rollback is the same
switch in reverse and takes seconds:

```bash
cd /root/storebaze-deploy
sed -i 's/^IMAGE_TAG=.*/IMAGE_TAG=<PREV>/' /root/.env    # the previous release, kept on the droplet
docker compose up -d --no-deps --pull never backend mcp merchant-fe landing
```

Then repeat §11.7.

Releases older than the previous one are no longer on the droplet. To go
further back, rebuild that commit (§11.4–§11.5). A release before
`manual-20261203-0905` (before StoreBaze Core) also needs the `mcp` service
stopped and removed, the compose file and Caddyfile of that time (this repo's
history), and Caddy reloaded (§11.11) — plan it rather than improvise it.

**Older manual releases.** The droplet keeps **the current and the previous
release** and nothing else (owner, 2026-11-22; the CI `:latest` images were
removed on 2026-12-03): the previous release is the rollback. Once a newer
release is confirmed healthy, remove the release before the previous one, its
four tags by name — never with a prune:

```bash
OLD=manual-YYYYMMDD-HHMM                    # older than the previous release
grep '^IMAGE_TAG=' /root/.env               # must NOT be $OLD
for r in storebaze-merchant-mt-be storebaze-merchant-mt-fe storebaze-landing control-panel; do
  docker rmi ghcr.io/jonayedahmed/$r:$OLD
done
```

`docker rmi` without `-f` refuses to delete an image a container still uses,
so a rebuilt service's old image goes only once nothing runs it. For a service
that was not rebuilt, the old tag is an alias of the image it still runs under
the current tag: removing it deletes nothing. If that container was created
under the old tag, `docker ps` then lists it by image id instead of by name
until the service is next recreated — the same image, still tagged with the
current release.

Then check that nothing stale is left:

```bash
docker images --format '{{.Repository}}:{{.Tag}}' | sort   # the current and previous release ×4 each, storebaze-caddy:local
docker images -f dangling=true                             # no rows
docker ps -a --filter status=exited --filter status=created --format '{{.Names}}'   # no rows
```

An untagged image or a stopped container that shows up here is removed by its
id or name (`docker rmi <id>`, `docker rm <name>`) after reading what it is —
still no prune, and no container is recreated for a cleanup.

Build cache (left by building `storebaze-caddy:local` on the droplet) holds
neither images nor volumes: `docker builder du` shows it, and
`docker builder prune -af` clears it. That is the one prune allowed here.

On 2026-12-17 the owner had every earlier release removed once `2234` was
verified (its record above); on 2026-12-18, once `manual-20261218-0520` was
verified, `2234`, `2316` and `0314` were removed the same way (the owner's
request). Since `manual-20261218-0859`, `0520` is the previous release; `0408`
is still there, its removal waiting for the owner. With
`manual-20261218-0919` (the owner's request) `0520` and `0408` were removed:
the droplet keeps the current and previous release again, and has since
(`0919` removed on 2026-12-24, once `manual-20261224-0718` was verified).
After `manual-20261224-2326` the older ones (`1945`, `0718`, `20261219-0350`)
were removed the same day (the owner's request): `2326` and `2319` are kept.
Removed with them: env copies whose values are all in the current files, a
Caddyfile copy that is in git, and the apt cache.
The last env copies (Stripe test mode) followed the same day: no `.bak-*` env
file is left. After `manual-20261225-0121` was verified, `2319` was removed, and
`2326` after `manual-20261225-0310`. After `manual-20261225-0353`, `0121` was
removed, and `0310` after `manual-20261225-0523`. During the releases of 2026-12-26 the
owner had every earlier release removed. On 2026-12-31, once `manual-20261231-2242`
was verified, the owner had `manual-20261229-0140`, `manual-20261229-0105` and
`manual-20261226-0759` removed too: **the droplet keeps the current release only, and
there is no rollback until the next release** (then `2242` is the previous one). That next
release was `manual-20270101-0100`; after `manual-20270101-0113` was verified, `2242` was
removed (the owner's request); after `manual-20270101-0231`, `0100` was, and
after `manual-20270101-0254`, `0113`; after `manual-20270101-0344`, `0231`;
after `manual-20270101-0352`, `0254` (the owner's request);
after `manual-20270101-0403`, `0344`; `0352` is the rollback.

**Restart, 2026-12-24 23:58 UTC** (the owner's approval), for a newer kernel.
Before it: the whole database exported and read back (every document identical),
the uploads and the settings copied off the server (settings encrypted) and
compared file by file. The API was away for about 23 seconds; all six containers
came back by themselves with the same images and no log errors.

Rollback returns the **code**, not the data. The backend writes at every
boot: it marks email campaigns cut off mid-send as interrupted, creates any
missing subscription plans and add-ons, and
re-provisions the four demo stores (database rows and demo images under
`/root/uploads`) whenever its demo-store definition differs from what is
stored (`SEED_DEMO_STORES`). A rolled-back backend re-provisions them to the
older definition. Apart from interrupted campaigns, merchant data is not
touched at boot. Its scheduled jobs (reconciliation every 15 min,
abandoned-cart reminders every 30 min, the account purge at 02:00 UTC) run on
their schedule, not at boot.

### 11.9 Automating again (later)

The GitHub Actions workflows were removed on 2026-12-03 (each service repo's
commit "Remove the GitHub Actions image workflow" says how to restore the
file). They only built and pushed `:latest` for the retired flow of §5. A
future pipeline should build what §11.4 builds — `origin/main`, the build
values from the droplet's env files, the revision label — tag each build with
a release tag rather than `:latest`, and keep the switch (§11.6), the checks
(§11.7) and the backend + merchant-fe pairing. Until then, §11 is the method.

### 11.10 What must never be touched

No step of the fallback reads, moves or deletes persistent data. Anything that
would is outside this procedure and needs its own decision.

| Persistent thing | Where | Never |
|---|---|---|
| Merchant/customer uploads | `/root/uploads` (bind mount, owned by uid 1001) | `rm`, `chown`, re-mounting, baking into an image |
| TLS certificates + ACME account | `storebaze_caddy_data` / `storebaze_caddy_config` volumes | `docker compose down -v`, `docker volume rm` / `prune`, `docker system prune --volumes` |
| Caddy | `storebaze-caddy` container, `/root/storebaze-deploy/Caddyfile` | restart, recreate, rebuild, `git pull` over it; a Caddyfile change is its own approved change, made only as in §11.11 |
| Secrets | `/root/envs/*/.env.production`, `/root/.env` | copying off the droplet, printing, editing — the one exception is the `IMAGE_TAG` line of `/root/.env` |
| Database | MongoDB Atlas (external) | any script, seed or migration run by hand as part of a deploy |

### 11.11 Changing the Caddyfile (reload, never restart)

Done three times so far: for StoreBaze Core (2026-12-03: the `auth.` and `mcp.`
hosts), with `manual-20261218-0859` (2026-12-18: no `Via` header) and after
`manual-20261231-2242` (the first four demo stores' addresses forward to the new ones). A
Caddyfile change affects every host, so it needs its own approval.

**The bind-mount trap.** `docker-compose.yml` mounts the single file
`./Caddyfile` into the container. A bind-mounted *file* follows its inode, not
its name: an editor or tool that saves by writing a new file and renaming it
over the old one (most editors, `sed -i`, `git checkout`) leaves the running
container reading the old, now unnamed file. That happened on 2026-09-02 (a
comment-only edit): until 2026-12-03 the container saw the 09-02 file of a
minute earlier, not the one on disk. Docker re-binds the path whenever the
container starts, so a restart would have picked up the file on disk — with
no warning. Always:

```bash
cd /root/storebaze-deploy
cp -p Caddyfile Caddyfile.bak-$(date -u +%Y%m%d)              # the rollback
# put the new file next to it as Caddyfile.new, then validate it in a
# throwaway container (no network; the compose env provides the Cloudflare
# token the DNS module checks):
docker run --rm --network none --env-file /root/.env \
  -v /root/storebaze-deploy/Caddyfile.new:/etc/caddy/Caddyfile:ro \
  --entrypoint caddy storebaze-caddy:local validate --config /etc/caddy/Caddyfile --adapter caddyfile
# → "Valid configuration"

cat Caddyfile.new > Caddyfile            # in place: same inode (check with stat -c %i before/after)
docker cp Caddyfile.new storebaze-caddy:/tmp/Caddyfile.current
docker exec storebaze-caddy caddy reload --config /tmp/Caddyfile.current --adapter caddyfile
```

Reloading from a copy inside the container works whether or not the mount
still follows the file on disk; the file on disk is what Caddy loads at its
next start. `caddy reload` is graceful: no dropped connections, no restart,
certificates kept. Check the routes Caddy now runs with
`docker exec storebaze-caddy wget -qO- http://127.0.0.1:2019/config/` (the
admin API answers inside the container only). Rollback: the same three
commands with the `.bak` file.
