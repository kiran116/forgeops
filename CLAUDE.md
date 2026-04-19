# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

ForgeOps is a Kubernetes deployment toolkit for the **Ping Identity Platform** (PingAM, PingIDM, PingDS, PingGateway). It provides Docker images, Kustomize overlays, and Helm charts alongside a custom `forgeops` CLI. The current release is 2025.1.2.

## Initial Setup

Before any `forgeops` subcommand (except `configure`) can run, Python dependencies must be installed:

```bash
./bin/forgeops configure
```

This installs packages from `lib/python/requirements.txt` into `lib/dependencies/` (avoids polluting the system Python). All other commands call `ensure_configuration_is_valid_or_exit.py` which gates on this step.

Python dependencies: `mergedeep==1.3.4`, `PyYAML==6.0.2`, `packaging==24.2`

## CLI Commands

The main entry point is `bin/forgeops`. It dispatches to `bin/commands/<command>`.

```bash
# Setup (required once)
./bin/forgeops configure

# Environment management (Kustomize overlays)
./bin/forgeops env [OPTIONS]        # Create/update overlay for a deployment
./bin/forgeops apply [OPTIONS]      # Apply Kubernetes configs to the cluster
./bin/forgeops delete [OPTIONS]     # Remove a deployment
./bin/forgeops wait [OPTIONS]       # Wait for pods to be ready
./bin/forgeops info [OPTIONS]       # Show deployment info (URLs, secrets, etc.)

# Image management
./bin/forgeops build -e <env> -p <profile> --push-to <registry> <component>
./bin/forgeops image [OPTIONS]      # Manage container image references in overlays

# Configuration
./bin/forgeops config [OPTIONS]     # Configure component settings
./bin/forgeops amster [OPTIONS]     # Run Amster for AM configuration management
./bin/forgeops upgrade-am-config    # Upgrade AM configuration between versions

# Global flags (work with all commands)
--debug     # Turn on debug output
--dryrun    # Print commands without executing
--help / -h
```

## Configuration Files

- `forgeops.conf` (gitignored) — runtime config sourced by the CLI. Copy from `forgeops.conf.example`.
- `~/.forgeops.conf` — user-level overrides, takes precedence over repo-level `forgeops.conf`.
- Key variables: `PUSH_TO` (container registry), `BUILD_PATH`, `KUSTOMIZE_PATH`, `HELM_PATH`, `BASE_REPO`, `DEPLOY_REPO`.

## Architecture

### Component Layout

Each Ping Identity Platform component (`am`, `idm`, `ds`, `ds-cts`, `ds-idrepo`, `ig`, `amster`, `admin-ui`, `end-user-ui`, `login-ui`) has a parallel structure across three subsystems:

| Subsystem | Path | Purpose |
|-----------|------|---------|
| Docker | `docker/<component>/` | Custom image build context on top of upstream base images |
| Kustomize | `kustomize/base/<component>/` | Base Kubernetes resource definitions |
| Kustomize | `kustomize/overlay/<env>/` | Environment-specific overrides |
| Helm | `charts/identity-platform/` | Single chart wrapping all components |

### Image Strategy

Base images are pulled from `us-docker.pkg.dev/forgeops-public/images-base` (upstream Ping product images). ForgeOps layers configuration, scripts, and customizations on top and pushes to `us-docker.pkg.dev/forgeops-public/images` (or your `PUSH_TO` registry). Docker builds are defined in `docker/docker-bake.hcl` using Docker Buildx with multi-platform (amd64/arm64) support.

### Environment/Overlay Model

Kustomize overlays are the primary deployment unit. An overlay is created via `forgeops env`, which generates a directory under `kustomize/overlay/<env>/` containing per-component `kustomization.yaml` and resource patches. The central `kustomize/base/platform/platform-config.yaml` holds shared settings (FQDN, replica counts, DS connection strings).

### Python Library (`lib/python/`)

Scripts in `bin/commands/` that are Python-based (`env`, `info`, `config`, `configure`, `image`) all share utilities in `lib/python/`:
- `utils.py` — subprocess execution, logging helpers, color output
- `defaults.py` — registry URLs, component lists, version constraints
- `constants.py` — filesystem paths derived from repo root detection (walks up until `README.md` is found)
- `releases.py` — release version resolution against `releases.forgeops.com`

The root path is detected dynamically: code walks up from `__file__` until it finds a directory containing `README.md`.

### Secrets

Secrets are managed by the [Secret Agent Operator](https://github.com/ForgeRock/secret-agent) via CRDs, mounted into pods at `/var/run/secrets/`. Kustomize `kustomize/base/secrets/` holds the SecretAgentConfiguration resources.

### Stateful vs. Stateless Components

- **StatefulSets**: `ds`, `ds-cts`, `ds-idrepo` — PersistentVolumes at `/opt/opendj/data`, support cloud-specific storage classes in `cluster/resources/`
- **Deployments**: `am`, `idm`, `ig`, UI components

### Helm Chart

`charts/identity-platform/` is the published Helm chart (separate from the `helm/` development directory). Chart version and `appVersion` are automatically updated by the CI pipeline to match the release extracted from `CHANGELOG.md`.

## CI/CD

`.github/workflows/main.yml` triggers on merge to `main`:
1. Builds all images via `docker buildx bake`
2. Extracts the release version from `CHANGELOG.md`
3. Updates Helm chart versions
4. Runs chart-releaser to publish the Helm chart
5. Creates a git tag and GitHub release with auto-generated notes

## External Tool Requirements

The `forgeops` CLI validates these minimum versions at runtime (see `utils.py::REQ_VERSIONS`):

| Tool | Minimum |
|------|---------|
| kubectl | v1.20.0 |
| kustomize | v4.2.0 |
| cert-manager | v1.5.1 |
| secret-agent | v1.1.5 |
| minikube (local) | v1.22.0 |

## Key Conventions

- Shell scripts source `lib/shell/stdlib.sh` for `runOrPrint`, `message`, `containsElement` helpers. All scripts respect `DEBUG`, `DRYRUN`, and `VERBOSE` environment variables.
- Python commands find the repo root by searching parent directories for `README.md` — do not move `README.md`.
- Component name `ds` in build contexts refers to the generic DS image; `ds-cts` and `ds-idrepo` are overlay-only differentiations using the same base image.
- Valid component names for the `env` command are defined in `lib/python/defaults.py::ENV_COMPONENTS_VALID`.
- `forgeops.conf` is never committed (gitignored). The `.example` files are the canonical templates.
