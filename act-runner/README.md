# `act-runner` Container Image

Custom `ubuntu:24.04` runner image for executing this repository's GitHub Actions workflows locally with [`act`](https://github.com/nektos/act).

## What's Included

Defined in [Dockerfile](Dockerfile):

- **Base image:** `ubuntu:24.04`
- **System packages:** `git`, `curl`, `unzip`, `ca-certificates`, `xz-utils`, `libicu74`
- **Node.js** (`NODE_VERSION`, default `22.24.0`): `node` binary installed to `/usr/local/bin/node` for JavaScript actions (such as `actions/checkout@v4`)
- **PowerShell 7** (`PWSH_VERSION`, default `7.7.1`): installed to `/opt/microsoft/powershell/7/pwsh` and symlinked at `/usr/bin/pwsh` for `shell: pwsh` steps

## Build

From the repository root:

```powershell
docker build -t local/act-runner:ubuntu-24.04 docker/act-runner
```

To override tool versions at build time:

```powershell
docker build `
  --build-arg NODE_VERSION=22.24.0 `
  --build-arg PWSH_VERSION=7.7.1 `
  -t local/act-runner:ubuntu-24.04 `
  docker/act-runner
```

## Usage with `act`

Map `ubuntu-latest` to the local image and pass `--pull=false` so `act` uses your locally built image. For example, to run [`.github/workflows/test-ephemeral-token.yml`](../../.github/workflows/test-ephemeral-token.yml):

```powershell
act workflow_dispatch `
  -W .github/workflows/test-ephemeral-token.yml `
  -P ubuntu-latest=local/act-runner:ubuntu-24.04 `
  --pull=false `
  -s CLOUDFLARE_MINTER_TOKEN="<your-minter-token>" `
  --var CLOUDFLARE_ACCOUNT_ID="<your-account-id>" `
  --var CLOUDFLARE_ZONE_ID="<your-zone-id>"
```
