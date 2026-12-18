---
name: mailgun-setup
description: Configure Mailgun MCP credentials and tool scoping
---

# Mailgun Setup

Guide the user through configuring Mailgun credentials for this platform.

Ask for:

- Whether they use Mailgun's US or EU region.
- Whether they want all MCP tools or a narrower tag set.

Explain:

- `MAILGUN_API_KEY` is required.
- The packaged MCP config omits `MAILGUN_API_REGION`, so the MCP server defaults to `us`.
- The packaged MCP config omits `MAILGUN_MCP_TAGS`, so the MCP server exposes all tags.
- For EU or narrowed tools, the user should set `MAILGUN_API_REGION` or `MAILGUN_MCP_TAGS` where the server can read them. Steps differ by platform; point them to "Set up your API key, region and tags" in the plugin repository README (https://github.com/mailgun/mailgun-plugins#set-up-your-api-key-region-and-tags). Some platforms have no supported way to set them on the installed plugin.

Show the user the configuration keys to add. Do not ask them to paste the secret into chat.
