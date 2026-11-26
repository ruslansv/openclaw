---
summary: "Bind modes, reaching host providers, the Claude CLI backend, Bonjour, and what persists"
read_when:
  - The container cannot reach a provider running on your host
  - You are deciding what to mount and back up
  - You want the Claude CLI backend inside the container
title: "Docker networking, providers, and storage"
sidebarTitle: "Networking and storage"
---

Bind modes, host-provider URLs, the Claude CLI backend, Bonjour/mDNS, and mounted state. Part of the [Docker](/install/docker) guide.

## LAN vs loopback

`scripts/docker/setup.sh` defaults `OPENCLAW_GATEWAY_BIND=lan` so `http://127.0.0.1:18789` on the host works with Docker port publishing.

- `lan` (default): host browser and host CLI can reach the published gateway port.
- `loopback`: only processes inside the container network namespace can reach the gateway directly.

<Note>
Use bind mode values in `gateway.bind` (`lan` / `loopback` / `custom` / `tailnet` / `auto`), not host aliases like `0.0.0.0` or `127.0.0.1`.
</Note>

## Host local providers

Inside the container, `127.0.0.1` is the container itself, not the host. Use `host.docker.internal` for providers running on the host:

| Provider  | Host default URL         | Docker setup URL                    |
| --------- | ------------------------ | ----------------------------------- |
| LM Studio | `http://127.0.0.1:1234`  | `http://host.docker.internal:1234`  |
| Ollama    | `http://127.0.0.1:11434` | `http://host.docker.internal:11434` |

The bundled setup uses those URLs as LM Studio/Ollama onboarding defaults, and `docker-compose.yml` maps `host.docker.internal` to the host gateway on Linux Docker Engine (Docker Desktop provides the same alias on macOS/Windows). Host services must listen on an address Docker can reach:

```bash
lms server start --port 1234 --bind 0.0.0.0
OLLAMA_HOST=0.0.0.0:11434 ollama serve
```

Using your own Compose file or `docker run`? Add the same mapping yourself, e.g. `--add-host=host.docker.internal:host-gateway`.

## Claude CLI backend in Docker

The official image does not pre-install Claude Code. Install and log in inside the container's `node` user, then persist that container home so image upgrades don't erase the binary or auth state.

For a new install, enable a persistent `/home/node` volume before running setup:

```bash
export OPENCLAW_IMAGE="ghcr.io/openclaw/openclaw:latest"
export OPENCLAW_HOME_VOLUME="openclaw_home"
./scripts/docker/setup.sh
```

For an existing install, stop the stack and reload the current `.env` values first — the setup script always rewrites `.env` from the current shell and defaults, it doesn't read the file on its own:

```bash
set -a
. ./.env
set +a
export OPENCLAW_HOME_VOLUME="${OPENCLAW_HOME_VOLUME:-openclaw_home}"
./scripts/docker/setup.sh
```

If `.env` contains values your shell can't source, re-export what you rely on manually first (`OPENCLAW_IMAGE`, ports, bind mode, custom paths, `OPENCLAW_EXTRA_MOUNTS`, sandbox, skip-onboarding). The generated overlay mounts the home volume for both `openclaw-gateway` and `openclaw-cli`; run the remaining commands with that overlay (and `docker-compose.override.yml` first, if you use one):

```bash
docker compose -f docker-compose.yml -f docker-compose.extra.yml run --rm \
  --entrypoint sh openclaw-cli -lc \
  'curl -fsSL https://claude.ai/install.sh | bash'
```

The native installer writes `claude` to `/home/node/.local/bin/claude`. The
OpenClaw image includes `/home/node/.local/bin` on `PATH`, so the bundled
Anthropic plugin resolves it without an adapter config override.

Log in and verify from the same persisted home:

```bash
docker compose -f docker-compose.yml -f docker-compose.extra.yml run --rm \
  --entrypoint /home/node/.local/bin/claude openclaw-cli auth login
docker compose -f docker-compose.yml -f docker-compose.extra.yml run --rm \
  --entrypoint /home/node/.local/bin/claude openclaw-cli auth status --text
docker compose -f docker-compose.yml -f docker-compose.extra.yml run --rm \
  openclaw-cli models auth login \
  --provider anthropic --method cli --set-default
docker compose -f docker-compose.yml -f docker-compose.extra.yml run --rm \
  openclaw-cli models list --provider anthropic
```

The login keeps `anthropic/*` model refs and runs them through the bundled `claude-cli` backend:

```bash
docker compose -f docker-compose.yml -f docker-compose.extra.yml run --rm \
  openclaw-cli agent \
  --agent main \
  --model anthropic/claude-sonnet-4-6 \
  --message "Say hello from Docker Claude CLI"
```

`OPENCLAW_HOME_VOLUME` persists the native install under `/home/node/.local/bin` and `/home/node/.local/share/claude`, plus Claude Code settings/auth under `/home/node/.claude` and `/home/node/.claude.json`. Persisting only `/home/node/.openclaw` is not enough; if you use `OPENCLAW_EXTRA_MOUNTS` instead of a home volume, mount all of those Claude paths into both services.

<Note>
For shared production automation or predictable Anthropic billing, prefer the Anthropic API-key path. Claude CLI reuse follows Claude Code's installed version, account login, billing, and update behavior.
</Note>

## Bonjour / mDNS

Docker bridge networking usually doesn't forward Bonjour/mDNS multicast (`224.0.0.251:5353`) reliably. When `OPENCLAW_DISABLE_BONJOUR` is unset, the bundled Bonjour plugin auto-disables LAN advertising once it detects it's running in a container, so it won't crash-loop retrying multicast the bridge drops. Set `OPENCLAW_DISABLE_BONJOUR=1` to force it off regardless of detection, or `0` to force it on (only on host networking, macvlan, or another network where mDNS multicast is known to work).

Use the published Gateway URL, Tailscale, or wide-area DNS-SD for Docker hosts otherwise. See [Bonjour discovery](/gateway/bonjour) for gotchas and troubleshooting.

## Storage and persistence

Docker Compose bind-mounts `OPENCLAW_CONFIG_DIR` to `/home/node/.openclaw`, `OPENCLAW_WORKSPACE_DIR` to `/home/node/.openclaw/workspace`, and `OPENCLAW_AUTH_PROFILE_SECRET_DIR` to `/home/node/.config/openclaw`, so those paths survive container replacement. When a variable is unset, `docker-compose.yml` falls back under `${HOME}`, or `/tmp` if `HOME` itself is missing, so `docker compose up` never emits an empty-source volume spec on bare environments.

That mounted config directory holds:

- `openclaw.json` for behavior config
- `state/openclaw.sqlite` for shared provider auth and `agents/<agentId>/agent/openclaw-agent.sqlite` for agent-local OAuth/API-key profiles
- `.env` for env-backed runtime secrets such as `OPENCLAW_GATEWAY_TOKEN`

The auth-profile secret directory stores the local encryption key used to recover legacy encrypted OAuth sidecar credentials. Keep it with your Docker host state, but separate from `OPENCLAW_CONFIG_DIR`.

Current OAuth token material is stored as plaintext in SQLite under `OPENCLAW_CONFIG_DIR`, including access, refresh, and ID-token values. The separate key mount does not encrypt current SQLite rows or protect these tokens from a state-only backup or copy. Treat the config directory and its backups as credentials.

Installed downloadable plugins store package state under the mounted OpenClaw home, so install records and package roots survive container replacement; gateway startup does not regenerate bundled-plugin dependency trees.

For high-churn SQLite and agent/session state, this fork also provides
`docker-compose.persistence.yml`. Its volumes are external, so Compose does not
delete them during `docker compose down -v`:

```bash
docker volume create openclaw_runtime_state_v1
docker volume create openclaw_runtime_agents_v1
export COMPOSE_FILE=docker-compose.yml:docker-compose.persistence.yml
docker compose up -d openclaw-gateway
```

Set `OPENCLAW_STATE_VOLUME` or `OPENCLAW_AGENTS_VOLUME` before startup to use
different existing volume names. Include the same overlay for every CLI,
backup, build, and lifecycle command; otherwise a one-off container sees the
stale directories hidden underneath those nested mounts.

Before an upgrade, create and verify a container-aware backup. Running the
backup command through Compose makes it see the active external volumes and
the bind-mounted workspace. Use the actual deployment's complete Compose file
set in its original order; omit the extra overlay below only if your deployment
does not use it:

```bash
mkdir -p backups/pre-upgrade
docker compose \
  -f docker-compose.yml \
  -f docker-compose.persistence.yml \
  -f docker-compose.extra.yml \
  run --rm -T \
  -v "$PWD/backups/pre-upgrade:/backup" \
  openclaw-cli backup create --output /backup --verify --json
```

The output directory must be writable by the container's `node` user. Keep the
archive with the previous image, deployment revision, `.env`, all Compose files,
and a separate protected copy of `OPENCLAW_AUTH_PROFILE_SECRET_DIR`. The native
archive does not automatically include arbitrary mounts, such as an SSH deploy
key stored in that secret directory. Treat all backup assets as credentials.

The shell helpers `scripts/migrate/backup-openclaw.sh` and
`scripts/migrate/restore-openclaw.sh` copy host directories; they do not capture
or restore Docker volume contents. They reject unsupported volume mounts before
changing Gateway lifecycle or active data. `--no-stop` does not bypass this
check. The helpers resolve the selected Compose configuration; stop-first
operations also check the existing Gateway mounts. With `--no-stop`, only the
selected configuration is checked, so it must describe the offline deployment.
Host copies of `.openclaw/state` and `.openclaw/agents` are not recovery points
for the external volumes mounted over them.

Native backups use consistent per-database SQLite snapshots, but are not atomic
across all databases and config. They also sanitize transient delivery state;
they do not preserve an exactly-once delivery continuation boundary. See
[Backup](/cli/backup) for included assets and exclusions.

Before upgrading, rehearse restoration with isolated volumes and no production
channel connections. `openclaw backup restore` extracts into a fresh staging
directory; it does not activate data in Docker volumes. Activation requires an
offline operator step to put the staged state and agent assets into the actual
volume destinations and restore the bind-mounted assets with the correct
ownership. Do not restore only the hidden host directories. See
[Restore a full archive](/install/backups#restore-a-full-archive).

SQLite schema upgrades can make an old image unable to open the new database,
so rollback requires the old image and matching pre-upgrade data. Verification
of an archive alone does not prove that the deployment can be restored.

For full VM persistence details, see [Docker VM Runtime - What persists where](/install/docker-vm-runtime#what-persists-where).

**Disk growth hotspots:** `media/`, per-agent SQLite databases, legacy session JSONL transcripts, the shared SQLite state database, installed plugin package roots, and rolling file logs under `/tmp/openclaw/`.
