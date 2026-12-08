# Changelog

## 0.1.0 (unreleased)

First version.

- Scans a folder with DerScanner (cloud or on-premise), writes SARIF 2.1.0, uploads it to GitHub code
  scanning and fails the job at a chosen severity (`fail-on`).
- Runs `derscanner-mcp@0.1.0` in CI mode. The client is installed without the API key in the
  environment and without install scripts; `actions/setup-node` and `github/codeql-action/upload-sarif`
  are pinned by commit SHA.
