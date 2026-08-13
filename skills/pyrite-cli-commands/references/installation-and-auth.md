# CLI installation and authentication

## Installation snapshot

The public
[v0.1.3 CLI README](https://github.com/PyriteCloud/cli/tree/v0.1.3#installation)
documents:

```bash
brew install pyritecloud/tap/pyrite
pyrite --version
```

Upgrade with:

```bash
brew upgrade pyrite
```

Windows PowerShell installer:

```powershell
irm "https://github.com/pyritecloud/cli/releases/latest/download/pyrite-installer.ps1" | iex
```

Docker invocation:

```bash
docker run --rm -it ghcr.io/pyritecloud/pyrite:latest
```

To generate a Dockerfile while mounting the current directory:

```bash
docker run --rm -it -v "$(pwd)":/tmp ghcr.io/pyritecloud/pyrite:latest docker init
```

For repeatable automation, resolve and pin a verified image tag or digest
instead of relying on `latest`.

Verify repository/docs before claiming another platform/package-manager installation method.

## Login/logout

`pyrite login` is an interactive browser-based login. `pyrite logout` removes
the stored session when present.

Do not assume interactive login is appropriate for CI. For CI/CD, verify a
currently supported public non-interactive authentication method before
constructing deployment steps.
