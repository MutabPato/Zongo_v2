# Zongo Deployment Runbook

## Environment Model

| Environment   | Host                  | Branch           | Coolify environment |
| ------------- | --------------------- | ---------------- | ------------------- |
| `local`       | Developer workstation | Current checkout | None                |
| `development` | Self-hosted server    | `develop`        | `development`       |
| `production`  | GCE VM                | `main`           | `production`        |

GitHub Actions publishes `ghcr.io/mutabpato/zongo` for every push to
`develop` and `main` for traceability. Coolify builds and deploys both remote
environments from their checked-out commits; published images are not deployed
by Coolify.

## Compose Contract

Each environment has one self-contained Compose file. Do not layer the files
together:

| Environment | Compose command/file                               | Source branch    | Notes                                                                                 |
| ----------- | -------------------------------------------------- | ---------------- | ------------------------------------------------------------------------------------- |
| Local       | `docker compose -f docker-compose.local.yml up -d` | Current checkout | Builds locally, applies migrations, and seeds the local admin.                        |
| Development | `docker compose -f docker-compose.dev.yml up -d`   | `develop`        | Managed by Coolify; builds the checked-out commit, then applies committed migrations. |
| Production  | `docker compose -f docker-compose.yml up -d`       | `main`           | Managed by Coolify; builds the checked-out commit, then applies committed migrations. |

The remote Compose files build a local image for each application service from
their repository checkouts. Each service has a distinct local tag so Coolify
can build it independently; BuildKit reuses the common Dockerfile layers.

Remote API, worker, and Admin services also join Coolify's external `coolify`
Docker network. This lets the Coolify Traefik proxy resolve their labelled
backends; do not remove that network attachment.

## Local Operation

```sh
cd zongo
cp infra/env/local.env.example .env.local
docker compose -f docker-compose.local.yml up -d
```

The local stack applies committed migrations automatically before starting the
API, worker, and admin services. The Admin container then upserts the local
admin identity from `.env.local` before it starts listening, so no separate
local seed command is needed.

API is available at `http://localhost:3000`; Admin is available at
`http://localhost:3002`; the worker deliberately has no host port. Postgres
and Redis are loopback-bound for local tooling only on ports `15432` and
`16379` by default; override `POSTGRES_HOST_PORT` or `REDIS_HOST_PORT` if
needed.

To use the published backend image for the current `develop` or `main`
commit, run these commands from `zongo` after creating `.env.local` above:

```sh
export ZONGO_BACKEND_IMAGE="ghcr.io/mutabpato/zongo:sha-$(git rev-parse HEAD)"
docker pull "$ZONGO_BACKEND_IMAGE"
docker compose --env-file .env.local -f docker-compose.local.yml build admin-panel
docker compose --env-file .env.local -f docker-compose.local.yml up -d --no-build --wait --wait-timeout 300
```

The published image runs the migration, API, worker, and AdminJS processes.
The admin panel has a separate Dockerfile and is built from the checkout. If
port `3000` is occupied, set `API_HOST_PORT` to a free port before starting
Compose. Check `/health/ready` on the selected API port and on Admin port
`3002`, and open `http://127.0.0.1:4173/backoffice/` to check the local panel.

Stop local services with:

```sh
docker compose -f docker-compose.local.yml down
```

## One-Time Admin Bootstrap

Bootstrap is an explicit, one-time operation. It creates an `ADMIN` identity
only when no identity already exists for `ADMIN_BOOTSTRAP_EMAIL`; it never
updates, promotes, unblocks, or replaces an existing identity. Store the email
and a unique Base32 TOTP secret in the environment's secret manager, then run
the command with `ALLOW_ADMIN_BOOTSTRAP=true`. The bootstrap event is recorded
in the append-only audit log and never includes the TOTP secret.

From a source checkout with `DATABASE_URL` configured, or with the raw
`POSTGRES_HOST`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, and `POSTGRES_DB`
variables configured:

```sh
ALLOW_ADMIN_BOOTSTRAP=true pnpm bootstrap:admin
```

For a deployed Compose container, run the compiled command as a one-off task
and pass `ALLOW_ADMIN_BOOTSTRAP`, `ADMIN_BOOTSTRAP_EMAIL`, and
`ADMIN_BOOTSTRAP_TOTP_SECRET` as runtime-only secrets. Remove the opt-in flag
and bootstrap credentials after the command succeeds.

## One-Time Coolify Setup

1. Install Coolify on the self-hosted development server and the GCE VM. Keep
   inbound access limited to `80`, `443`, and restricted SSH; do not publish
   application, Postgres, or Redis ports.
2. Confirm Docker Compose v2 is available on each host with
   `docker compose version`. If the command is unavailable, install the
   `docker-compose-plugin` from Docker's official APT repository before
   debugging Coolify's Compose configuration errors.
3. Create one Docker Compose application per remote environment using this
   repository and base directory `/zongo`: use `docker-compose.dev.yml` with
   the `develop` branch for development, and `docker-compose.yml` with the
   `main` branch for production. Enable Coolify Git-push auto-deploy for both
   resources so each push builds and deploys its checked-out commit.
   Configure the Compose resource as follows:

   | Coolify field                                                                       | Value                                     |
   | ----------------------------------------------------------------------------------- | ----------------------------------------- |
   | Build pack                                                                          | Docker Compose                            |
   | Base directory                                                                      | `/zongo`                                  |
   | Compose location, development                                                       | `docker-compose.dev.yml`                  |
   | Compose location, production                                                        | `docker-compose.yml`                      |
   | Raw Compose content, custom build/start commands, pre/post commands, container name | Leave empty                               |
   | Preserve repository during deployment                                               | Off                                       |
   | Escape special characters in labels                                                 | Off; Traefik labels interpolate hostnames |

4. Populate Coolify runtime variables from the matching file in `infra/env/`.
   Mark passwords and admin secrets as runtime-only and secret. Enter raw,
   unencoded passwords: Zongo encodes Postgres credentials only when Prisma
   requires a URL, while runtime services receive the password as a discrete
   connection field. Do not define `DATABASE_URL` in Coolify. Keep `NODE_ENV` runtime-only; setting it at build time can omit Node
   development dependencies needed to build the image.
5. Create separate public DNS records for `API_HOSTNAME`. Configure
   `ADMIN_HOSTNAME` in Tailscale split DNS, pointing at the target server's
   Tailnet address, and do not create a public DNS record for it. This reduces
   accidental exposure, but it is not an authorization boundary.
6. Install Tailscale on every admin client and each deployment server. Admin
   access is authorized by its email-and-TOTP login; Docker source NAT prevents
   Traefik from reliably enforcing a client Tailscale IP allow-list.
   If a host has no public inbound address, use the procedure in
   `coolify-github-cloudflare-tunnel.md` for the Coolify dashboard and GitHub App.

Coolify provides the isolated Compose network and Traefik proxy. Do not add a
custom Compose network or direct host port mapping to remote deployments.

## Release Procedure

### Development

1. Push or merge to `develop`. Coolify receives the Git webhook, checks out
   that commit, and builds the development Compose image locally. GitHub may
   still publish a matching image for traceability, but it does not deploy it.
2. `docker-compose.dev.yml` runs `prisma migrate deploy` before API, worker,
   and Admin start. Verify the deployment job and the Coolify health checks.

### Production

1. Push or merge to `main`. Coolify receives the Git webhook, checks out and
   builds that commit, then runs `prisma migrate deploy` before starting API,
   worker, and Admin.
2. Confirm `/health/live` and `/health/ready` for API and admin via their
   intended routes. Confirm the worker is healthy in Coolify and has no
   externally routed hostname.

## Rollback and Acceptance

Roll back by selecting and redeploying a prior compatible commit in Coolify
only after confirming it is compatible with the current database schema. Never
roll back by deleting database volumes or reversing committed migrations
without a recovery plan.

Accept a remote deployment only when:

- the public API hostname returns `200` from `/health/ready`;
- the admin hostname works from a Tailscale client and requires a valid
  email-and-TOTP login;
- Postgres and Redis are healthy and have no host-published ports;
- the worker is healthy but has no domain or host port; and
- Coolify reports successful health checks before routing traffic.

## Known Deployment Failure Modes

| Symptom                                                                      | Cause                                                                                                                                                            | Resolution                                                                                                                                                          |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Coolify warns that `NODE_ENV=production` is available at build time          | Build-time production mode can omit development dependencies.                                                                                                    | Mark `NODE_ENV` runtime-only in Coolify.                                                                                                                            |
| Admin repeatedly restarts with `EACCES: permission denied, mkdir '.adminjs'` | AdminJS defaults to a relative `.adminjs` asset directory. The working directory supplied by an orchestrator can be unwritable for the unprivileged `node` user. | Keep `ADMIN_JS_TMP_DIR=/tmp/adminjs` on the `admin` Compose service. This is an absolute, container-writable location; it requires no Coolify environment variable. |
| Redis warns that `vm.overcommit_memory` is disabled                          | Host kernel tuning is incomplete. The warning does not prevent startup but can affect persistence under memory pressure.                                         | On the server, set `vm.overcommit_memory = 1` using the host's standard sysctl configuration and reload it.                                                         |
| AdminJS warns about `connect.session()` MemoryStore                          | The current browser-session store is process-local and unsuitable for a scaled production control plane.                                                         | Treat this as a production hardening item: replace it with a persistent session store before scaling AdminJS beyond one process.                                    |
