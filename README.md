# DerScanner Security Scan

GitHub Action that scans your code with [DerScanner](https://derscanner.com/?utm_source=github&utm_medium=agents) static analysis,
uploads the findings to the repository's **Security > Code scanning** tab as SARIF, and fails the
job when findings at a chosen severity or above remain.

## Usage

1. In DerScanner open **Account > Access Data > Token & Password** and create an API token.
   No account yet? Request a free pilot at [derscanner.com/agents](https://derscanner.com/agents?utm_source=github&utm_medium=agents).
2. Add the token to your repository as the secret `DERSCANNER_API_KEY`
   (**Settings > Secrets and variables > Actions**).
3. Add `.github/workflows/derscanner.yml`:

```yaml
name: DerScanner
on:
  push:
    branches: [main]
  pull_request:
permissions:
  contents: read
  security-events: write   # needed to upload SARIF
jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: DerScanner/derscanner-scan-action@v1
        with:
          api-key: ${{ secrets.DERSCANNER_API_KEY }}
          fail-on: critical
```

## Inputs

| Input | Default | Meaning |
|---|---|---|
| `api-key` | (required) | DerScanner API token. Pass it from a secret. |
| `url` | `https://cloud.derscanner.com` | DerScanner address; set your own for an on-premise installation. |
| `path` | `.` | Folder to scan, relative to the repository root. |
| `fail-on` | `critical` | Fail the job when findings at this level or above remain: `critical`, `medium`, `low`, `info` or `none`. |
| `project-name` | folder name | DerScanner project to scan into; an existing project with this name is reused. |
| `languages` | detected | Comma-separated DerScanner language ids, for example `PYTHON,JAVA`. |
| `sarif-file` | `derscanner.sarif` | Where the SARIF results are written. |
| `upload-sarif` | `true` | Upload the SARIF file to GitHub code scanning. |
| `wait-minutes` | `30` | How long to wait for the scan to finish. |
| `package` | `derscanner-mcp@0.1.1` | npm package of the DerScanner client the action runs. Change only to pin another version. |

Outputs: `sarif-file` (path of the SARIF file) and `exit-code` (`0` passed, `1` findings at
`fail-on` or above, `2` scan error).

## On-premise DerScanner

Set `url` to your DerScanner address. The runner must be able to reach it, so for a DerScanner inside
your network use a self-hosted runner. If the server uses a self-signed or private-CA certificate, put
the CA certificate (PEM) on the runner and set `NODE_EXTRA_CA_CERTS` for the job:

```yaml
jobs:
  scan:
    runs-on: self-hosted
    env:
      NODE_EXTRA_CA_CERTS: /etc/ssl/company-ca.pem
    steps:
      - uses: actions/checkout@v4
      - uses: DerScanner/derscanner-scan-action@v1
        with:
          api-key: ${{ secrets.DERSCANNER_API_KEY }}
          url: https://derscanner.example.corp
```

Do not switch certificate checks off (`NODE_TLS_REJECT_UNAUTHORIZED=0`).

## What is sent where

The action packs the folder in `path` into a zip archive (respecting `.gitignore`, never including
`.env` files or private keys) and uploads it to the DerScanner address in `url`. The scan and its
results are stored in your DerScanner account. The SARIF file is uploaded to GitHub only when
`upload-sarif` is `true`.

The action runs [`derscanner-mcp`](https://github.com/DerScanner/derscanner-mcp) in its CI mode; the
same package connects AI coding agents (Claude Code, Cursor, Codex, Copilot) to DerScanner.

## License

MIT
