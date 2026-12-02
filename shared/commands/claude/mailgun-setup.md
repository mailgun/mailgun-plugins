---
name: mailgun-setup
description: Configure Mailgun MCP credentials and tool scoping
---

# Mailgun Setup

Guide the user through configuring Mailgun credentials for this platform.

Ask for:

- Whether they use Claude Code in a terminal or the Claude desktop app.
- Whether they use Mailgun's US or EU region.
- Whether they want all MCP tools or a narrower tag set.

Explain:

- `MAILGUN_API_KEY` is required. The packaged `.mcp.json` reads it from the environment as `${MAILGUN_API_KEY}`, so the user sets an environment variable and does not edit the plugin's config files or put the key in them.
- Claude Code in a terminal: add `export MAILGUN_API_KEY="key-..."` to the shell profile, open a new terminal, and restart Claude Code.
- Claude desktop app on macOS: the app does not read shell profile exports when launched from the Dock or Finder. Run `launchctl setenv MAILGUN_API_KEY "key-..."` in Terminal, then fully quit and reopen the app. The value lasts until the user logs out.
- In the desktop app, the Mailgun MCP server runs in the Code tab and in Cowork sessions on this computer. Chat conversations don't start local MCP servers, so Mailgun tools aren't available there.
- The packaged MCP config omits `MAILGUN_API_REGION`, so the MCP server defaults to `us`. EU users set `MAILGUN_API_REGION=eu` the same way as the API key.
- The packaged MCP config omits `MAILGUN_MCP_TAGS`, so the MCP server exposes all tags. To narrow tools, set `MAILGUN_MCP_TAGS` the same way as the API key.

Show the user the exact commands with placeholder values. Do not ask them to paste the secret into chat.
