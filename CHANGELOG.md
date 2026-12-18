# Changelog

Each release is tagged `v<version>` and published as a GitHub Release with installable Claude and Gemini archives. See [docs/release-process.md](docs/release-process.md).

## Unreleased

## 0.2.0

- Add a docs-only Codex plugin backed by the hosted Mailgun Docs MCP. It installs from the repo marketplace, so it has no release archive.
- Pin plugin MCP startup configs to `@mailgun/mcp-server@2.4.0`.
- Build Claude and Gemini release archives with `npm run build`, and attach them to a GitHub Release when a `v*` tag is pushed.
- Add `npm run bump <version>` and fail validation when package, manifest (Codex included), and marketplace versions disagree.
- Also attach the Claude archive as `mailgun-claude.zip`.

## 0.1.2

- Pin plugin MCP startup configs to `@mailgun/mcp-server@2.3.1`.
