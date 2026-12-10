<div align="center">

# docker-compose-portainer

**Compose / Swarm stacks and K3s manifests · Portainer · self-hosted**

This repo **is** a public collection of **Docker Compose / Docker Swarm** stack files and generic **K3s manifests** for self-hosted applications, designed to deploy via [Portainer](https://www.portainer.io/), the Docker CLI, or `kubectl` / Helm. It **is not** an app codebase with a build/test pipeline, and it does not describe any specific deployment: hosts, domains and secrets are placeholders.

[![Python](https://img.shields.io/badge/Python-optional_utilities-3776AB?logo=python&logoColor=white)](docker/automated-multimedia-server/pyproject.toml)
<br/>
[![Docker](https://img.shields.io/badge/Docker-Compose_and_Swarm-2496ED?logo=docker&logoColor=white)](docker/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-K3s_manifests-326CE5?logo=kubernetes&logoColor=white)](k3s/)

</div>

---

## Table of contents

- [Overview](#overview)
- [Architecture](#architecture)
- [External integrations](#external-integrations)
- [Adding a stack](#adding-a-stack)
- [Build & local development](#build--local-development)
- [Testing](#testing)
- [CI/CD](#cicd)
- [Deployment & rollback](#deployment--rollback)
- [Publishing apps to the internet](#publishing-apps-to-the-internet)
- [Configuration](#configuration)
- [Security & data handling](#security--data-handling)
- [Operations & runbooks](#operations--runbooks)
- [Repository layout](#repository-layout)
- [Contributing & conventions](#contributing--conventions)
- [Glossary](#glossary)
- [Ownership & support](#ownership--support)

---

## Overview

The repo gives homelab and self-hosting operators ready-to-adapt manifests for common applications. Nothing runs from the repo itself: each stack runs on the Docker host or K3s cluster where you deploy it.

The manifests use environment variables and neutral defaults so they can be adapted to different deployments.

Top-level layout: [`docker/`](docker/) for Compose/Swarm stacks, [`k3s/`](k3s/) for Kubernetes manifests — one folder per service inside each of them.

See **[STACKS.md](STACKS.md)** for the full list of services, variants (standalone vs Swarm), and links to service-specific READMEs.

| Module | Role |
|---|---|
| [`docker/`](docker/) | Docker Compose / Swarm stacks, one folder per service |
| [`k3s/apps/`](k3s/apps/) | Generic K3s manifests, one app per folder |
| [`k3s/helm/`](k3s/helm/) | Helm values for cluster infrastructure: Traefik, Authentik, Portainer |
| [`k3s/configs/`](k3s/configs/) | Shared non-secret examples: placement, Rook StorageClass, MetalLB pool, NVIDIA plugin |
| [`k3s/docs/`](k3s/docs/) | K3s-only guides |
| [`k3s/scripts/`](k3s/scripts/) | Helper script conventions; it holds only a README today |
| [`STACKS.md`](STACKS.md) | Service catalog |

No module runs in CI: the repo has no CI.

| | |
|---|---|
| **Language / build** | YAML (Compose, Swarm, Kubernetes manifests, Helm values); nothing to build |
| **Storage** | Docker: host paths under `/opt/<service>/…` or named volumes. K3s: PVCs on a documented `StorageClass` |
| **Runtime** | Docker Engine with the Compose plugin, optional Swarm, Portainer; K3s with `kubectl` and Helm |
| **Owner** | The repository owner; there is no `CODEOWNERS` file |

---

## Architecture

The repo is a source of manifests; an operator picks one and deploys it by one of three routes.

```mermaid
flowchart LR
    Op(["Operator<br/>workstation"])
    Users(["Clients<br/>internet"])
    DockerDir["docker/<br/>Compose and Swarm YAML"]
    K3sDir["k3s/<br/>manifests and Helm values"]
    Portainer["Portainer<br/>Stacks UI"]
    Cli["Docker CLI<br/>compose / stack deploy"]
    Kube["kubectl / Helm"]
    Host["Docker host<br/>standalone or Swarm"]
    Cluster["K3s cluster"]
    Npm["Nginx Proxy Manager<br/>Docker proxy"]
    Traefik["Traefik<br/>K3s proxy"]
    Vol[("Host paths<br/>named volumes")]
    Pvc[("PVCs<br/>StorageClass")]
    Reg["Image registries"]
    Acme["Let's Encrypt"]

    Op --> DockerDir
    Op --> K3sDir
    DockerDir -->|"paste YAML or Git repository"| Portainer
    DockerDir --> Cli
    K3sDir --> Kube
    Portainer --> Host
    Cli --> Host
    Kube --> Cluster
    Host --> Vol
    Cluster --> Pvc
    Host -->|"image pull"| Reg
    Cluster -->|"image pull"| Reg
    Users -->|"HTTPS 80/443"| Npm
    Users -->|"HTTPS 80/443"| Traefik
    Npm --> Host
    Traefik --> Cluster
    Npm -->|"ACME from the UI"| Acme
    Traefik -->|"ACME DNS-01"| Acme
```

The operator takes a manifest from `docker/` or `k3s/` and sets its variables. Docker stacks go through Portainer or the Docker CLI to a standalone host or a Swarm; K3s manifests go through `kubectl` or Helm to the cluster. The runtime pulls the images and keeps data in host paths, named volumes or PVCs. Published apps receive traffic through the reverse proxy of each orchestrator, which obtains the certificates from Let's Encrypt.

---

## External integrations

| Integration | Upstream | Direction | Purpose | Auth |
|---|---|---|---|---|
| Portainer | Portainer Server and Agent `2.45.1` | → out | Deploys stacks from pasted YAML or a Git repository | Admin user created at first login |
| Portainer API | [Portainer API (EE 2.45.1)](https://api-docs.portainer.io/?edition=ee&version=2.45.1) | → out | Target for agents and automation | — |
| Image registries | Docker Hub, `ghcr.io`, `lscr.io`, `quay.io`, `docker.n8n.io`, `nvcr.io` | ← in | Images referenced by the manifests | None declared in the manifests |
| Helm chart repositories | `traefik/traefik`, `authentik/authentik`, `portainer/portainer` | ← in | Cluster infrastructure releases under [`k3s/helm/`](k3s/helm/) | — |
| Let's Encrypt | ACME | → out | TLS certificates for NPM and Traefik | — |
| Cloudflare DNS | DNS API | → out | ACME DNS-01 challenge for Traefik | `CF_DNS_API_TOKEN` from Secret `traefik-cloudflare-dns` |

- **Per-stack upstreams:** each application talks to its own upstream services; its service sheet or YAML header documents them.
- **Optional:** Portainer is recommended, not required. Every stack also deploys with the CLI.

---

## Adding a stack

> [!IMPORTANT]
> This is a public repo. Never commit hostnames, internal IPs, personal paths, real domains, passwords, API keys or kubeconfigs. Sanitize to variables and placeholders first ([`AGENTS.md`](AGENTS.md)).

1. **Create the folder:** `docker/<service>/` with a `*.yaml` manifest (Compose, or `*-swarm.yaml` for Swarm).
2. **Document the variables:** the YAML header lists the required env vars.
3. **Add the optional files:** a `.env.example` template without secrets and a `<service>.md` or `README.md` sheet.
4. **Follow the conventions:** see [Contributing & conventions](#contributing--conventions).
5. **Add it to the catalog:** one row in [`STACKS.md`](STACKS.md).
6. **Validate it** before opening a pull request.

```bash
docker compose -f docker/<service>/<file>.yaml config   # validate Compose syntax (needs Docker + Compose plugin)
bash -n docker/<service>/*.sh                           # lint shell helpers, if the stack ships any
```

Existing Docker folders keep their names (for example `firefly-III`, `linkding_app`, `local_llm`).

<details><summary><b>Adding a K3s app</b></summary>

Create `k3s/apps/<app>/` with a `README.md`, `namespace.yaml`, `app.yaml` and, when needed, `postgres.yaml`, `ingress.yaml` and a `*.env.example`. New K3s apps use lowercase-hyphen names. The full steps and the per-app layout are in [`k3s/README.md`](k3s/README.md).

```bash
kubectl apply --dry-run=client -k k3s/apps/<app>/                   # dry-run the manifests when a cluster is available
helm template <release> <chart> -f k3s/helm/<app>-values.yaml       # render Helm values when applicable
```

</details>

---

## Build & local development

There is nothing to build. To use a stack you need a container runtime and, optionally, Portainer.

> [!NOTE]
> Prerequisites:
>
> - Docker Engine with the [Compose plugin](https://docs.docker.com/compose/install/)
> - (Optional) Docker Swarm initialized for `*-swarm.yaml` stacks
> - (Recommended) [Portainer](https://docs.portainer.io/) for web-based deployment (2.45 LTS on Docker; 3.x STS is Kubernetes-first — see [Installing Portainer](#installing-portainer))
> - (Optional, for `k3s/`) `kubectl` and (when used) Helm

- **Optional Python utilities:** [`docker/automated-multimedia-server/`](docker/automated-multimedia-server/) ships Plex helper scripts. They are not required to deploy any stack; setup is in its [`README.md`](docker/automated-multimedia-server/README.md).

### Installing Docker (Ubuntu / Debian)

<details><summary><b>Ubuntu</b></summary>

```bash
# Refresh the package index and install the prerequisites
sudo apt update
sudo apt install lsb-release gnupg2 apt-transport-https ca-certificates curl software-properties-common -y
# Add Docker's GPG key and apt repository
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/docker.gpg
sudo add-apt-repository "deb [arch=$(dpkg --print-architecture)] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
# Install Docker Engine, the CLI, containerd and the Compose plugin
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-compose-plugin -y
```

</details>

<details><summary><b>Debian</b></summary>

```bash
# Refresh the package index and install the prerequisites
sudo apt update
sudo apt install lsb-release gnupg2 apt-transport-https ca-certificates curl software-properties-common -y
# Add Docker's GPG key and apt repository
sudo curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/docker.gpg
sudo add-apt-repository "deb [arch=$(dpkg --print-architecture)] https://download.docker.com/linux/debian $(lsb_release -cs) stable"
# Install Docker Engine, the CLI, containerd and the Compose plugin
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-compose-plugin -y
```

</details>

### Installing Portainer

We pin **Portainer 2.45.1 LTS** for the Docker quickstart below: 2.45 is the last 2.x line (maintained with security/bug fixes), and it is the last line with a separate CE build.

> [!NOTE]
> **Preparing for Portainer 3:** per the [3.0 announcement](https://www.portainer.io/blog/portainer-3-0-is-coming), 3.x starts as STS, is Kubernetes-first, and ships **no separate CE build** (it stays free for the community via 3 Nodes Free instead). Docker/Podman environments keep working but receive no new capabilities, so start evaluating 3.x on Kubernetes — see [`k3s/helm/portainer/`](k3s/helm/portainer/). Until then, agents and automation should target the current API docs: [Portainer API (EE 2.45.1)](https://api-docs.portainer.io/?edition=ee&version=2.45.1).

### Portainer Server (2.45.1 LTS)

```bash
docker volume create portainer_data   # volume that keeps the Portainer data

docker run -d \
  -p 8000:8000 \
  -p 9443:9443 \
  --name portainer \
  --restart=always \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v portainer_data:/data \
  portainer/portainer-ce:2.45.1       # server, pinned to this exact version
```

Open `https://<your-host>:9443`, create the admin user, and connect to the local Docker environment.

### Portainer Agent (optional, must match the server tag)

Install on remote Docker hosts you want to manage from a central Portainer instance:

```bash
docker run -d \
  -p 9001:9001 \
  --name portainer_agent \
  --restart=always \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v /var/lib/docker/volumes:/var/lib/docker/volumes \
  -v /:/host \
  portainer/agent:2.45.1              # agent, same tag as the server
```

Then add the environment in Portainer → **Environments** → **Add environment** → **Agent**.

> [!NOTE]
> `:lts` tracks the latest LTS release and `:sts` the latest STS; `:2.45.1` pins this exact version. Server and agent tags must match. See [Portainer on Docker](https://docs.portainer.io/start/install-ce/server/docker/linux) and the [3.0 announcement](https://www.portainer.io/blog/portainer-3-0-is-coming) before adopting 3.x.

---

## Testing

> [!IMPORTANT]
> There is no test suite. Validate every file you touch with the checks below before opening a pull request.

```bash
docker compose -f docker/<service>/<file>.yaml config               # Compose files: validate syntax
bash -n <script>                                                    # every shell script touched
kubectl apply --dry-run=client -k k3s/apps/<app>/                   # K3s manifests, when a cluster is available
helm template <release> <chart> -f k3s/helm/<app>-values.yaml       # Helm values, when applicable
```

- No CI runs these checks; they are manual.
- No linter, formatter or git hooks are configured.
- Never commit output logs.

---

## CI/CD

This repository does not currently use GitHub Actions: there is no `.github/` directory and no other CI. Automation changes are reviewed by pull request ([`docs/github-hardening.md`](docs/github-hardening.md)).

---

## Deployment & rollback

Deployment is manual and happens outside the repo, on your own Docker host or K3s cluster. Do not assume a private orchestrator, SSH access or auto-redeploy webhooks exist.

| Unit | URL / path | Workflow |
|---|---|---|
| Compose stack (standalone) | `docker/<service>/<file>.yaml` | Portainer stack or `docker compose` |
| Swarm stack | `docker/<service>/<file>-swarm.yaml` | Portainer stack or `docker stack deploy` |
| K3s app | `k3s/apps/<app>/` | `kubectl apply -k` |
| Helm release | `k3s/helm/<release>/` | `helm upgrade --install` — see [`k3s/helm/README.md`](k3s/helm/README.md) |

- **Persistent state:** host directories referenced by `${...}` variables and named volumes on Docker; PVCs on K3s. The repo versions manifests only, not data.
- **Standalone or Swarm:** [`STACKS.md`](STACKS.md) explains when to choose each variant.
- **Rollback:** no rollback procedure or tooling is defined in the repo.

### Deploying a stack

**Via Portainer**

1. **Stacks → Add stack**
2. Paste the YAML from the service folder (or connect a Git repository)
3. Set **Environment variables** — **do not wrap values in quotes**
4. Create host directories referenced by `${...}` variables before deploying
5. Deploy

**Via CLI (Docker)**

```bash
docker compose -f docker/<service>/<file>.yaml --env-file docker/<service>/.env.example up -d   # Standalone Compose
docker stack deploy -c docker/<service>/<file>-swarm.yaml <stack-name>                          # Swarm
```

**Via CLI (K3s)**

```bash
kubectl apply --dry-run=client -k k3s/apps/<app>/   # Dry-run first (see k3s/README.md for conventions)
kubectl apply -k k3s/apps/<app>/                    # then apply
```

---

## Publishing apps to the internet

Deploying gets an app running inside your network; **publishing** exposes it to the internet through a reverse proxy: a single public entry (ports 80/443) that routes each hostname to the right backend and terminates TLS. Each orchestrator in this repo has its own standard proxy:

| | Docker (`docker/`) | K3s (`k3s/`) |
|---|---|---|
| Proxy | **Nginx Proxy Manager (NPM)** | **Traefik** |
| Configure via | Web UI (point-and-click proxy hosts) | CLI + config-as-code (YAML values, Ingress, routers) |
| TLS | Let's Encrypt from the UI | Let's Encrypt via ACME DNS-01 resolver |
| Best for | Homelab beginners | Users comfortable with manifests and Helm |
| Start here | [`docker/nginx-proxy-manager-goaccess/`](docker/nginx-proxy-manager-goaccess/) | [`k3s/docs/ingress-traefik.md`](k3s/docs/ingress-traefik.md) |

### Docker → NPM (UI-friendly)

NPM wraps Nginx in an admin UI: you create proxy hosts, request certificates, and attach access lists in the browser instead of editing config files. That makes it the recommended path if you are starting out with a home server. The stack also ships GoAccess log analytics and a hardened header template:

- Stack + walkthrough: [`docker/nginx-proxy-manager-goaccess/`](docker/nginx-proxy-manager-goaccess/) (see [`README.md`](docker/nginx-proxy-manager-goaccess/README.md), [`GoAccess.md`](docker/nginx-proxy-manager-goaccess/GoAccess.md))
- Alternative on Docker: a Traefik-based stack lives in [`docker/traefik/`](docker/traefik/) if you prefer Traefik everywhere — but on single-host Docker, NPM is the simpler choice.

### K3s → Traefik (config-as-code)

On K3s there is no click-to-configure proxy: Traefik is installed with Helm and everything (entrypoints, certificates, middlewares, routers) is declared in YAML. It is more powerful and Git-friendly, but expects you to be at ease with the CLI, manifests, and Helm values — noticeably less beginner-friendly than NPM:

- Publishing guide (dual Ingress/file-provider model, Cloudflare real IP, Authentik SSO, ACME): [`k3s/docs/ingress-traefik.md`](k3s/docs/ingress-traefik.md)
- Install + shared middlewares: [`k3s/helm/traefik/`](k3s/helm/traefik/)
- SSO provider: [`k3s/helm/authentik/`](k3s/helm/authentik/) · cluster UI: [`k3s/helm/portainer/`](k3s/helm/portainer/)

---

## Configuration

Each stack is configured with environment variables, set in Portainer or in a local `.env` (gitignored). The repo holds no credentials: you generate them and keep them outside git. Copy the matching `.env.example` (when present) to `.env` and adjust paths for your host.

Variables differ per stack; the YAML header of each manifest lists the ones it needs. These are the recurring patterns:

| Variable | Example / default | Notes |
|---|---|---|
| `APP_DATA_PATH` | `${APP_DATA_PATH:-/opt/appname}` | Pattern for data paths; each stack uses its own name, such as `MEALIE_DATA_DIR` |
| `OLLAMA_BASE_URL` | `${OLLAMA_BASE_URL:-http://ollama-host:11434}` | Pattern for service URLs: a placeholder host, never an internal IP |
| `TZ` | `${TZ:-UTC}` | Time zone, in the stacks that expose it |
| `DB_PASSWORD`, `MYSQL_ROOT_PASSWORD` | `CHANGEME` | Secret placeholders, as in [`docker/snipeit/.env.example`](docker/snipeit/.env.example) |
| `CF_DNS_API_TOKEN` | `<CLOUDFLARE_DNS_API_TOKEN>` | Traefik ACME DNS-01 token on K3s, read from Secret `traefik-cloudflare-dns` |

The repo commits templates only; your filled copies stay local:

| File pattern | Purpose |
|---|---|
| `.env.example`, `.env.template` | Committed template for a Docker stack |
| `*-k3s.env.example`, `secrets.env.example` | Committed template for a K3s Secret or Helm secrets |
| `*-values.yaml` | Committed Helm values with placeholders |
| `.env`, `.env.local`, `*-k3s.env`, `my-*-values.yaml` | Your local copies; gitignored |

There are no CI secrets or variables, because there is no CI.

---

## Security & data handling

> [!WARNING]
> This is a public repo. It holds no personal data and no real credentials; every host, domain and secret in the manifests is a placeholder. Keep it that way.

- **Never commit:** `.env`, `.env.local`, `*-k3s.env`, `*.kubeconfig` / `kubeconfig*.yaml`, real passwords, API keys, tokens, personal domains or per-cluster state.
- **Commit instead:** `.env.example` / `.env.template` / `*-values.yaml` with placeholders, documented in the manifest header.
- **Gitignore:** [`.gitignore`](.gitignore) already excludes the local env files, kubeconfigs, `my-*-values.yaml` and the Traefik `acme.json`.
- **K3s secrets:** manifests reference Secret names, never secret values.
- **CI credentials:** none; the repo has no CI.
- **GitHub security (Seguridad de GitHub):** [Controles, motivo, verificación y reversión](docs/github-hardening.md), in Spanish.
- **Reporting a vulnerability:** there is no `SECURITY.md` and no documented reporting channel.

---

## Operations & runbooks

The repo has no runbooks of its own: operations depend on where you deploy. These documents hold the detail.

| Doc | What it covers |
|---|---|
| [`STACKS.md`](STACKS.md) | Service catalog, variants, standalone vs Swarm, environment files |
| [`AGENTS.md`](AGENTS.md) | Rules for agents and contributors, essential commands, destructive operations policy |
| [`k3s/README.md`](k3s/README.md) | K3s layout, per-app conventions, generic deploy, adding an app |
| [`k3s/apps/README.md`](k3s/apps/README.md) | K3s app index and defaults |
| [`k3s/helm/README.md`](k3s/helm/README.md) | Helm releases: Traefik, Authentik, Portainer |
| [`k3s/docs/ingress-traefik.md`](k3s/docs/ingress-traefik.md) | Publishing K3s apps with Traefik |
| [`k3s/configs/README.md`](k3s/configs/README.md) | Shared non-secret K3s configuration |
| [`k3s/scripts/README.md`](k3s/scripts/README.md) | Conventions for K3s helper scripts |
| [`docker/nginx-proxy-manager-goaccess/README.md`](docker/nginx-proxy-manager-goaccess/README.md) | Reverse proxy walkthrough with NPM and security headers |
| [`docker/nginx-proxy-manager-goaccess/GoAccess.md`](docker/nginx-proxy-manager-goaccess/GoAccess.md) | GoAccess log formats and sample config |
| [`docker/rclone/README.md`](docker/rclone/README.md) | rclone sync stack, its variables and a bind-mount gotcha (Spanish) |
| [`docker/automated-multimedia-server/README.md`](docker/automated-multimedia-server/README.md) | Media stacks and the optional Python utilities |
| [`docs/github-hardening.md`](docs/github-hardening.md) | Repository automation on GitHub (Spanish) |

Each `docker/<service>/` folder also has a `<service>.md` sheet or a `README.md` with its files, deploy steps and variables.

### References

- [Docker documentation](https://docs.docker.com)
- [Portainer documentation](https://docs.portainer.io)
- [Docker Compose specification](https://docs.docker.com/compose/compose-file/)

---

## Repository layout

```text
docker-compose-portainer/
├── README.md              # This file
├── STACKS.md              # Service catalog
├── AGENTS.md              # Agent / contributor rules
├── docker/                # Compose / Swarm stacks (one folder per service)
│   └── <service-name>/
│       ├── *.yaml         # Compose or Swarm manifest
│       ├── .env.example   # Optional template (no secrets)
│       └── README.md      # Optional service notes
├── k3s/                   # Generic K3s manifests (one app per folder)
│   ├── apps/<app>/        # namespace.yaml, app.yaml, ingress.yaml, …
│   ├── helm/              # Shared Helm values
│   ├── scripts/           # Helper scripts
│   ├── docs/              # K3s-only guides
│   └── configs/           # Shared non-secret configuration
├── docs/                  # Repository documentation (GitHub hardening)
└── .gitignore             # Local env files, kubeconfigs, ACME state, editor and OS files
```

[`.gitignore`](.gitignore) excludes `.env`, `.env.local`, `*-k3s.env`, kubeconfigs, `my-*-values.yaml`, `acme.json`, `.venv/` and editor or OS files. It also ignores `*.log`, `*.txt`, `*.csv` and `*.json`, with `requirements.txt` as the exception.

---

## Contributing & conventions

[`AGENTS.md`](AGENTS.md) is the canonical guide for agents and contributors. There is no `CONTRIBUTING.md` and no pull request template.

All Docker stacks follow these rules so they work for third parties:

1. **No hardcoded user home paths** — `${APP_DATA_PATH:-/opt/appname}`
2. **No internal IPs** — `${OLLAMA_BASE_URL:-http://ollama-host:11434}`
3. **Secrets via env vars** — Set in Portainer or a local `.env` (gitignored)
4. **Neutral storage defaults** — `/opt/<service>/…` or named volumes
5. **Comments document variables** — Each YAML header lists required env vars

K3s manifests follow the same spirit (no personal hosts, IPs, or paths; secrets never committed) — see [`k3s/README.md`](k3s/README.md) for the per-app layout.

<details><summary><b>More rules</b></summary>

- **Language:** `AGENTS.md` stays in English; elsewhere, match the language of the file you edit.
- **No invention:** do not invent paths, IPs or commands; link to the doc that owns the fact.
- **Destructive operations:** deleting volumes or PVCs, resetting a cluster, changing ingress or DNS, and rewriting git history need an explicit yes from the user. Env gates (`*_YES=yes`) are not approval.
- **K3s files:** one concern per file (namespace, app, database, ingress).
- **Shell scripts:** `set -euo pipefail`, and `bash -n <script>` before committing.

</details>

---

## Glossary

| Term | Meaning |
|---|---|
| Stack | One deployable YAML manifest in a `docker/<service>/` folder |
| `standalone` | Single-host Docker Compose variant |
| `swarm` | Docker Swarm stack variant, in a `*-swarm.yaml` file |
| `gpu` | Variant that requires NVIDIA or AMD GPU passthrough |
| NPM | Nginx Proxy Manager, the standard reverse proxy for the Docker stacks |
| File-provider router | Traefik router declared in YAML instead of a standard `Ingress`; the advanced publishing path on K3s |

---

## Ownership & support

- **Owner:** the repository owner. There is no `CODEOWNERS` file.
- **Support:** no support channel is documented. Changes go through pull requests.
- **License:** MIT — see individual stack upstream licenses for application-specific terms. There is no `LICENSE` file in the repo root.
