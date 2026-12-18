# Mailgun Plugin Setup

## Required Credential

Set `MAILGUN_API_KEY` to a Mailgun private API key before starting the MCP server. For EU accounts, set `MAILGUN_API_REGION=eu`.

```bash
export MAILGUN_API_KEY="key-..."
export MAILGUN_API_REGION="us"
```

Use a scoped key when a workflow only needs sending. Use account credentials only when diagnostics or account administration require them.

## Optional Region and Tool Scoping

Packaged plugin configs only require `MAILGUN_API_KEY`. The MCP server defaults to US region and all tool tags. To use the EU region or expose only a subset of tools, set the optional variables where the server can read them:

```bash
export MAILGUN_API_REGION="eu"
export MAILGUN_MCP_TAGS="send,inspect"
```

Besides `send`, `validate`, `optimize` and `inspect`, it also accepts toolsets such as `send.templates`, `core` and `dynamic`. See [tag filtering](https://github.com/mailgun/mailgun-mcp-server#tag-filtering) for every value.

How to set them depends on the platform:

- Claude Code: the server inherits Claude Code's environment. Export the variables before starting Claude Code, or add them to the `env` block of `~/.claude/settings.json`.
- Gemini CLI: extensions don't inherit shell variables, and the extension declares only `MAILGUN_API_KEY`. Define a `mailgun` server in `~/.gemini/settings.json` with the variables in its `env` block. It takes precedence over the extension's server.
- Grok Build (formerly Cursor): plugin-managed MCP config is read-only. Use the standalone server config from the MCP server README instead of the plugin.

## Local MCP Development Override

The packaged plugins use the published npm package by default. To test a local checkout of `mailgun-mcp-server`, replace the MCP command in the platform config with:

```json
{
  "command": "node",
  "args": ["../mailgun-mcp-server/dist/mailgun-mcp.js"]
}
```

Build the server checkout first, then restart the agent platform so it reloads the MCP configuration.
