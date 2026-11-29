# Twenty CRM on Pergola

Self-hosted [Twenty CRM](https://twenty.com) running on the
[Pergola](https://pergola.cloud) container platform — defined as code in
[`pergola.yaml`](pergola.yaml), with a matching setup for local development via
[Docker Compose](docker-compose.yml).

**Live instance:** https://twenty-pergola-twenty-prod.apps.pergola.cloud

---

## Table of Contents

- [Architecture](#architecture)
- [Repository Layout](#repository-layout)
- [Local Setup (Docker Compose)](#local-setup-docker-compose)
- [Environment Variables Reference](#environment-variables-reference)
- [Deployment on Pergola](#deployment-on-pergola)
- [Operations](#operations)
- [Troubleshooting](#troubleshooting)
- [Links](#links)

---

## Architecture

Twenty is deployed as four cooperating containers. The same topology is used
locally (Docker Compose) and in production (Pergola):

```text
                      ┌──────────────────────────────────────────────┐
                      │                 Pergola prod                 │
                      │                                              │
 Browser ── HTTPS ──▶ │  ┌────────┐  :3000   ┌────────┐              │
                      │  │ server │◀────────▶│  redis │  job queue   │
                      │  └───┬────┘  :6379   └────────┘  (noeviction) │
                      │      │ :5432                                  │
                      │      │        ┌────────┐                      │
                      │      └───────▶│postgres│  10Gi volume         │
                      │               └────────┘  /var/lib/postgresql│
                      │                                              │
                      │  ┌────────┐  same image as server,           │
                      │  │ worker │  runs queue workers + cron jobs  │
                      │  └────────┘                                  │
                      └──────────────────────────────────────────────┘
```

| Component  | Role                                                                                                                                         |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `server`   | NestJS API + frontend. Runs DB migrations and registers cron jobs on boot.                                                                   |
| `worker`   | Queue worker. Same image as `server`, started with `yarn worker:prod`. Handles background jobs (imports, email/calendar sync, workflow runs). |
| `postgres` | Primary datastore. Data persists on a 10Gi volume at `/var/lib/postgresql/data`.                                                             |
| `redis`    | Job queue (BullMQ). Runs with `--maxmemory-policy noeviction` — **required**, otherwise silent job loss can occur when memory pressure triggers eviction. |

**Version pinning:** we pin a full release tag (`v2.38.1`), never `latest`.
Aliases like `v2` or `latest` are not accepted by Twenty's install tooling and
make upgrades non-reproducible. Bump the tag in `pergola.yaml` /
`docker-compose.yml` deliberately (see [Upgrades](#upgrades)).

---

## Repository Layout

```text
pergola-twenty/
├── README.md           # this file
├── pergola.yaml        # Pergola project manifest (production topology)
├── docker-compose.yml  # local development stack
└── .env.example        # template for local setup; copy to .env
```

---

## Local Setup (Docker Compose)

### Prerequisites

- Docker Engine + Docker Compose v2 (both up-to-date)
- **At least 2 GB of RAM** available to Docker — insufficient memory causes
  random process crashes inside the containers
- `openssl` (for secret generation)

### Quickstart

```bash
# 1. Clone this repository
git clone git@github.com:SebSchroen/pergola-twenty.git
cd pergola-twenty

# 2. Create your env file from the template
cp .env.example .env

# 3. Generate the secrets and paste them into .env
openssl rand -base64 32   # → ENCRYPTION_KEY
openssl rand -base64 32   # → APP_SECRET (legacy fallback, recommended)
openssl rand -hex 32      # → PG_DATABASE_PASSWORD

# 4. Set SERVER_URL in .env (must match how you access the app)
#    Local machine:  SERVER_URL=http://localhost:3000

# 5. Start the stack
docker compose up -d

# 6. Open http://localhost:3000 and create your workspace
#    The first user to sign up becomes the admin.
```

### Stopping and resetting

```bash
docker compose down          # stop containers, keep data volumes
docker compose down -v       # ⚠️ stop AND delete all data volumes
```

### HTTPS note (local)

Browsers treat `http://localhost` as a secure context, so clipboard and other
secure-context browser features work locally without TLS. On a real domain,
HTTPS **is** required for some browser features (e.g. clipboard API). In
production on Pergola, TLS is terminated by the platform ingress automatically.

---

## Environment Variables Reference

All variables live in `.env` (local) or the stage's config-data (Pergola).

### Core (must be set)

| Variable | Example | Notes |
| --- | --- | --- |
| `SERVER_URL` | `https://twenty.example.com` | Public URL of your instance. The UI resolves the API from the browser origin, but the **server** uses `SERVER_URL` for generated links (emails, OAuth callbacks), secure-cookie HTTPS detection, and AI file attachments. Must match how users access the app in their browsers. |
| `ENCRYPTION_KEY` | `openssl rand -base64 32` | Encrypts all secrets at rest (OAuth tokens, TOTP secrets, app variables). **Losing this key means losing access to every secret stored in the database.** Store it in a secrets manager. |
| `APP_SECRET` | `openssl rand -base64 32` | Legacy fallback used only when `ENCRYPTION_KEY` is unset. Recommended to set it anyway for compatibility. |
| `PG_DATABASE_PASSWORD` | `openssl rand -hex 32` | Postgres password. **Must not contain special characters** (`@`, `/`, `#`, `%`, …) — it is inserted unencoded into the connection URL. Use hex. |

### Database & queue (defaults match this repo)

| Variable | Default | Notes |
| --- | --- | --- |
| `PG_DATABASE_USER` | `postgres` | |
| `PG_DATABASE_NAME` | `default` | |
| `PG_DATABASE_HOST` | `db` (compose) / component name (Pergola) | |
| `PG_DATABASE_PORT` | `5432` | |
| `REDIS_URL` | `redis://redis:6379` | |

### Storage

| Variable | Default | Notes |
| --- | --- | --- |
| `STORAGE_TYPE` | `local` | `local` (filesystem) or `S_3`. |
| `STORAGE_S3_REGION` | — | Required when `STORAGE_TYPE=S_3`. AWS region or provider slug (e.g. `fr-par` for Scaleway). |
| `STORAGE_S3_NAME` | — | Bucket name. **Empty breaks every upload** when `STORAGE_TYPE=S_3`. |
| `STORAGE_S3_ACCESS_KEY_ID` / `STORAGE_S3_SECRET_ACCESS_KEY` | — | Optional; omit to use the AWS default credential chain. |
| `STORAGE_S3_ENDPOINT` | — | Only for S3-compatible services (MinIO, …) or AWS VPC endpoints. Leave unset for native AWS S3. |
| `STORAGE_S3_PRESIGNED_URL_ENABLED` | `false` | Browser talks to the bucket directly; requires bucket CORS config. |

For production, S3 (or S3-compatible: MinIO, Scaleway, DO Spaces) is
recommended so files survive container replacement and scale across instances.

### Configuration mode

| Variable | Default | Notes |
| --- | --- | --- |
| `IS_CONFIG_VARIABLES_IN_DB_ENABLED` | `true` | `true` (default): most settings are managed in the **admin panel** (Settings → Admin Panel → Configuration Variables) and take effect immediately. `false`: everything must be set in env vars and requires restarts; the admin panel becomes read-only. |

**Env-only variables** (cannot be set in the admin panel):
`PG_DATABASE_URL`/`PG_DATABASE_*`, `SERVER_URL`, `ENCRYPTION_KEY`,
`FALLBACK_ENCRYPTION_KEY`, `IS_MULTIWORKSPACE_ENABLED`.

### Multi-workspace (SaaS mode)

| Variable | Default | Notes |
| --- | --- | --- |
| `IS_MULTIWORKSPACE_ENABLED` | `false` | ⚠️ **Not usable on Pergola** — per-tenant subdomains need wildcard DNS, and Pergola ingress is fixed-host only. Keep `false` on Pergola. |
| `DEFAULT_SUBDOMAIN` | `app` | Only relevant in multi-workspace mode. |
| `IS_WORKSPACE_CREATION_LIMITED_TO_SERVER_ADMINS` | `false` | Restrict workspace creation to server admins in multi-workspace mode. |

### Integrations (configured via admin panel by default)

Google (Gmail/Calendar) and Microsoft 365 need OAuth apps with the documented
redirect paths:

- Google SSO: `https://{your-domain}/auth/google/redirect`
- Google APIs: `https://{your-domain}/auth/google-apis/get-access-token`
- Microsoft SSO: `https://{your-domain}/auth/microsoft/redirect`
- Microsoft APIs: `https://{your-domain}/auth/microsoft-apis/get-access-token`

Microsoft integration additionally requires an M365 license per syncing user.
Full walkthrough: https://docs.twenty.com/developers/self-host/capabilities/setup

---

## Deployment on Pergola

The production stack is fully declared in [`pergola.yaml`](pergola.yaml).
A Pergola project is bound to this git repository; the manifest in the built
commit is the source of truth for what runs.

### One-time project creation

```bash
# Create the project bound to this repo (public repo → no deploy keys needed)
pergola create project pergola-twenty \
  --git-url git@github.com:SebSchroen/pergola-twenty.git \
  --display-name "Twenty CRM"

# Create the production stage
pergola create stage prod -p pergola-twenty --type prod --display-name "Prod"
```

### Binding secrets before the first release

```bash
# generate (never commit these!)
openssl rand -hex 32    > /tmp/twenty_pg_password      # no special chars allowed
openssl rand -base64 32 > /tmp/twenty_encryption_key
openssl rand -base64 32 > /tmp/twenty_app_secret

# bind to the stage config (values are passed by reference, never in chat)
pergola add config-data default -p pergola-twenty -s prod \
  --env PG_DATABASE_PASSWORD="$(cat /tmp/twenty_pg_password)" \
  --env ENCRYPTION_KEY="$(cat /tmp/twenty_encryption_key)" \
  --env APP_SECRET="$(cat /tmp/twenty_app_secret)" \
  --env SERVER_URL="https://twenty-pergola-twenty-prod.apps.pergola.cloud"
```

### Deploy workflow

```bash
pergola push build   -p pergola-twenty --branch main
pergola list build   -p pergola-twenty                # wait for main_bN = succeeded
pergola push release -p pergola-twenty -s prod -b main_bN -c default
pergola list component -p pergola-twenty -s prod     # all four components running
pergola logs component server -p pergola-twenty -s prod
```

A release only "accepts" — verify via `pergola list component` (all four
`running`) and `pergola list release -p pergola-twenty -s prod` (`deployed`).

### Public URL

The `server` component declares an ingress with `host: twenty`, which Pergola
resolves to `https://twenty-pergola-twenty-prod.apps.pergola.cloud` with
managed TLS. The full URL pattern is
`<host>-<project>-<stage>.apps.pergola.cloud`.

`SERVER_URL` in config-data must match this URL exactly — the server uses it
for generated links (emails, OAuth callbacks) and secure-cookie detection.

### Config-only changes

Admin-panel settings (config mode `IS_CONFIG_VARIABLES_IN_DB_ENABLED=true`,
the default) are stored in the database and take effect immediately — no
release needed. Changes to Pergola config-data keys require a new release:

```bash
pergola add config-data default -p pergola-twenty -s prod --env SOME_KEY=value
pergola push release -p pergola-twenty -s prod -c default
```

## Operations

### Backup and restore

```bash
# create
pergola create backup -p pergola-twenty -s prod --display-name "pre-change"
pergola list backup   -p pergola-twenty -s prod
pergola get backup    <backup-id> -p pergola-twenty -s prod   # wait until every storages[].ready

# restore (⚠️ replaces the stage's current state — confirm deliberately)
pergola suspend stage -p pergola-twenty -s prod
pergola restore backup <backup-id> -p pergola-twenty -s prod
pergola resume stage  -p pergola-twenty -s prod
```

### Upgrades

1. Bump the pinned tag in `pergola.yaml` (e.g. `v2.38.1` → `v2.39.0`) — **full
   release tags only**, as published on [Docker Hub](https://hub.docker.com/r/twentycrm/twenty/tags).
2. Commit + push, `pergola push build --branch main`, wait for `succeeded`.
3. **Take a backup first** (see above), then `pergola push release`.
4. Watch `pergola logs component server` — the entrypoint runs pending DB
   migrations automatically on boot (`database:init:prod` / `upgrade`).

---

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `EACCES: permission denied, mkdir '/app/packages/twenty-server/.local-storage/...'` on signup | Mounted volume is root-owned; container runs as uid 1000 | Fixed in this repo via root-run `chown` at startup (see git history). If a freshly provisioned volume shows the issue again, redeploy — the startup wrapper re-chowns it. |
| `could not translate host name "$(PG_DATABASE_HOST)"` | Env interpolation resolved `$(VAR)` literally because referenced vars were declared **after** the interpolating entry | Pergola resolves `$(VAR)` in list order; referenced env entries must be declared **before** the value that interpolates them. |
| `CredentialsProviderError: Could not load credentials from any providers` | `STORAGE_TYPE=S_3` without resolvable credentials | Set `STORAGE_S3_ACCESS_KEY_ID`/`..._SECRET_ACCESS_KEY`, or ensure the AWS default credential chain works. |
| Generic "upload failed" errors in the UI | Real S3/local error only visible server-side | `docker compose logs server` (local) or `pergola logs component server` (Pergola). |
| Clipboard/copy buttons don't work on your domain | Browser features need a secure context | Serve over HTTPS (on Pergola TLS is automatic). |
| `AADSTS90094` on Microsoft connect | Tenant requires admin consent | Admin clicks "Grant admin consent for {tenant}" on the app registration's API permissions page. |
| Server crash-loops right after deploy, then recovers | Postgres not ready yet (no `depends_on` support on Pergola) | Self-heals via restarts; Twenty retries the DB connection. |

More: https://docs.twenty.com/developers/self-host/capabilities/troubleshooting

---

## Links

- Twenty self-hosting docs: https://docs.twenty.com/developers/self-host/capabilities/docker-compose
- Setup & configuration reference: https://docs.twenty.com/developers/self-host/capabilities/setup
- Key rotation (without downtime): https://docs.twenty.com/developers/self-host/capabilities/key-rotation
- Securing your instance: https://docs.twenty.com/developers/self-host/capabilities/security
- Config variable technical reference: https://github.com/twentyhq/twenty/blob/main/packages/twenty-server/src/engine/core-modules/twenty-config/config-variables.ts
- Pergola manifest spec: https://docs.pergola.cloud/pergola_project_manifest_spec.yaml
- Pergola CLI docs: https://docs.pergola.cloud/docs/cli.md
