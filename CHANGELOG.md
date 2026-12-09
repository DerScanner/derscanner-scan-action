# Changelog

## 0.1.2

- Runs `derscanner-mcp@0.1.2` (clear error when `url` is not a DerScanner API).
- derscanner.com links carry source tags.

## 0.1.1

- Runs `derscanner-mcp@0.1.1`.
- README: on-premise DerScanner with a self-hosted runner and a private CA (`NODE_EXTRA_CA_CERTS`).

## 0.1.0

First version.

- Scans a folder with DerScanner (cloud or on-premise), writes SARIF 2.1.0, uploads it to GitHub code
  scanning and fails the job at a chosen severity (`fail-on`).
- Runs `derscanner-mcp` in CI mode. The client is installed without the API key in the
  environment and without install scripts; `actions/setup-node` and `github/codeql-action/upload-sarif`
  are pinned by commit SHA.
