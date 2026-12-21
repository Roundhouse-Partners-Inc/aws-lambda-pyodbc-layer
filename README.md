# aws-lambda-pyodbc-layer

Builds AWS Lambda layers that let Python Lambda functions talk to Microsoft SQL Server through [pyodbc](https://pypi.org/project/pyodbc). Each layer is a zip that bundles pyodbc, unixODBC (compiled from source) and the Microsoft ODBC driver, for one Python version and one driver version. Roundhouse teams use it by attaching the published layer to a Lambda function; anyone else can download the zips from a GitHub release.

**Status:** active. Built and tested on GitHub-hosted runners. Tagged releases publish layers to the Production AWS account (`us-east-1`). x86_64 only; arm64 is not supported.

## How it works

Everything is a Docker build plus GitHub Actions. There is no application code besides a small test handler.

| Path | What it is |
|---|---|
| `versions.json` | Single source of truth for versions: Python (split into `al2` and `al2023`), Microsoft ODBC driver majors, unixODBC |
| `Dockerfile-al2` | Builds on Amazon Linux 2 (Python 3.10 and 3.11; uses `openssl11-devel` and `yum`) |
| `Dockerfile-al2023` | Builds on Amazon Linux 2023 (Python 3.12 and newer; uses `openssl-devel` and `dnf`) |
| `lambda/lambda_function.py` | Test handler: connects to SQL Server and runs `SELECT @@VERSION` |
| `test/check_mssql.sh` | Waits (30 tries, 5 s apart) until the SQL Server test container answers |
| `test/check_lambda.sh` | Calls the handler through the Lambda Runtime Interface Emulator and fails on a non-200 or a 500 body |
| `.github/workflows/` | `build.yml`, `check-updates.yml`, `dependabot-auto-merge.yml` (see Tests and CI) |
| `.github/dependabot.yml` | Weekly GitHub Actions version updates |
| `SECURITY.md` | How to report a vulnerability |

The Python version decides the base image, because of OpenSSL compatibility. Each Dockerfile installs build tools and pyenv, compiles unixODBC into `/opt`, installs the Microsoft driver (`msodbcsql17` or `msodbcsql18`), writes `/opt/odbcinst.ini` and `/opt/odbc.ini`, then for each Python version installs pyodbc into `/opt/python` and zips `/opt` into `/opt/artifacts/`.

```mermaid
flowchart LR
  V[versions.json] --> B[build: Dockerfile-al2 + Dockerfile-al2023]
  B --> Z[layer zips]
  Z --> T[test: SQL Server 2022 + Lambda RIE]
  T --> R[release: GitHub Release]
  R --> P[publish: Lambda layer, Production account]
```

Layer zip name: `pyodbc-layer-{python}-mssql{driver}-unixODBC{version}.zip`. Published Lambda layer name: `pyodbc-layer-python{version with dots as dashes}-mssql{driver}`, for example `pyodbc-layer-python3-12-mssql18`.

## Setup

To use a layer, download the zip you need from the GitHub Releases page (or use the published layer in the Production account), create a Lambda layer from it, and add it to your function with a matching Python runtime. The layer installs pyodbc under `python/` and the driver and unixODBC under `/opt`.

To build locally you need Docker (not available on every workstation; the CI workflow is the reference). Run the same commands the workflow runs:

```bash
# Amazon Linux 2 (Python 3.10, 3.11)
docker build -f Dockerfile-al2 --platform linux/amd64 \
  --build-arg PYTHON_VERSIONS="3.10,3.11" \
  --build-arg MSODBC_VERSION=18 \
  --build-arg UNIXODBC_VERSION=2.3.14 \
  -t pyodbc-lambda-layer:multi-python-al2 .

# Amazon Linux 2023 (Python 3.12, 3.13, 3.14)
docker build -f Dockerfile-al2023 --platform linux/amd64 \
  --build-arg PYTHON_VERSIONS="3.12,3.13,3.14" \
  --build-arg MSODBC_VERSION=18 \
  --build-arg UNIXODBC_VERSION=2.3.14 \
  -t pyodbc-lambda-layer:multi-python-al2023 .

# Copy the zips out of the images
ID=$(docker create pyodbc-lambda-layer:multi-python-al2)
docker cp $ID:/opt/artifacts/. . && docker rm $ID
ID=$(docker create pyodbc-lambda-layer:multi-python-al2023)
docker cp $ID:/opt/artifacts/. . && docker rm $ID
```

## Config and secrets

- **Versions:** edit `versions.json` (Python lists per base image, `msodbc` list, `unixodbc` string). CI reads it; do not hard-code versions elsewhere.
- **Test database password:** `MSSQL_SA_PASSWORD`, set as an env value in `build.yml` for the throwaway SQL Server test container. It is a disposable test value, not a real credential. `check_mssql.sh` has the same value inline. The handler reads it from the environment and takes the driver version from the event (`msodbc_version`).
- **Publishing:** no stored secrets. `build.yml` uses GitHub OIDC to assume `GitHubActionsDeployRole` in the SharedServices account (386930771048), then chains to `GitHubActionsCrossAccountRole` in Production (344349181969). Those roles are defined outside this repo.
- Workflows use the built-in `GITHUB_TOKEN` only.

## Tests and CI

There is no local test runner; tests run in CI.

- `build.yml` runs on pushes to `main` and `feature/**`, pull requests, and `v*.*.*` tags. Jobs: `load-versions` (reads `versions.json`), `build` (both Dockerfiles per driver version, uploads zips), `test` (each Python x driver combination: starts SQL Server 2022, unzips the layer, runs the handler in the Lambda RIE image, checks the response), `release` (tags only: GitHub Release with all zips), `publish` (tags only: publishes layer versions to Production, driver 18 only).
- `check-updates.yml` runs Mondays 09:00 UTC (and on demand). It looks up new Python runtimes (3.10+), Microsoft driver and unixODBC versions, and opens a PR that edits `versions.json`.
- `dependabot-auto-merge.yml` auto-merges Dependabot PRs that are not major version bumps.

To test a change, push a `feature/...` branch or open a PR and watch `build.yml`.

## Deploy or release

Merge to `main`, then push a tag like `v1.3.2`. The tag run builds, tests, creates the GitHub Release and publishes the driver-18 layers to Production. There is no `DEPLOY.md`.

## Gotchas and history

- The repo started as a fork of `vickyboston20/aws-lambda-pyodbc-layer` (by Vigneshwar Thiyagarajan); the MIT license is in `LICENSE`.
- Python 3.9 was dropped on 2026-01-02; supported Python is now 3.10 to 3.14 (see `versions.json`).
- The Legacy AWS account was removed from the publish matrix on 2026-03-27; only Production is published to. That change is on `main` but not yet in a release tag: the latest tag is `v1.3.1` (2026-01-12), so the next tag will be the first to publish without Legacy.
- Only driver 18 is published to AWS; driver 17 zips exist only as build artifacts and release downloads.
- The GitHub Release body text in `build.yml` is stale (mentions Python 3.9 and unixODBC 2.3.12); the release notes are also auto-generated.
- Latest tag at time of writing: `v1.3.1` (2026-01-12).

## Where to read more

- `CLAUDE.md`: condensed build and architecture notes for coding assistants.
- `SECURITY.md`: reporting vulnerabilities.
- [pyodbc](https://github.com/mkleehammer/pyodbc), [Microsoft ODBC driver docs](https://learn.microsoft.com/en-us/sql/connect/odbc/linux-mac/installing-the-microsoft-odbc-driver-for-sql-server), [unixODBC](https://www.unixodbc.org/download.html).
