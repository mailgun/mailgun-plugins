# Mailgun Plugins

Mailgun Plugins helps developers use Mailgun from agent tools like Grok Build (formerly Cursor), Claude Code, and Gemini CLI. Each package connects the agent to [`@mailgun/mcp-server`](https://github.com/mailgun/mailgun-mcp-server) and adds practical workflows for common Mailgun tasks, including domain setup, delivery diagnostics, suppressions, template QA, email preview QA, and platform operations.

- Not a developer? Start with the Help Center article [Mailgun's MCP Server](https://help.mailgun.com/hc/en-us/articles/36036396917787-Mailgun-s-MCP-Server).
- To run the MCP server on its own, without these plugins, see the [`mailgun-mcp-server` README](https://github.com/mailgun/mailgun-mcp-server#readme).
- For terminals, scripts and CI/CD without an AI tool, use the [Mailgun CLI](https://github.com/mailgun/mailgun-cli) (`@mailgun/cli`). It's an early preview and can't send email yet.

## Choose your setup

Find the AI tool you use and follow its path.

| Tool | Setup path | Details |
| --- | --- | --- |
| Grok Build (formerly Cursor) | Install the Mailgun plugin from the Marketplace. Package: `plugins/mailgun-cursor`. | [Mailgun plugin](https://cursor.com/marketplace/sinch/mailgun-cursor), [steps](#grok-build-formerly-cursor) |
| Claude Code | Run `/plugin marketplace add mailgun/mailgun-plugins`, then `/plugin install mailgun-claude@mailgun`. Package: `plugins/mailgun-claude`. | [steps](#claude-code) |
| Gemini CLI | Run `gemini extensions install https://github.com/mailgun/mailgun-plugins --ref gemini-extension`. Package: `plugins/mailgun-gemini`. | [steps](#gemini-cli) |
| Claude Desktop | Not installed from this repo for now. Add the MCP server to `claude_desktop_config.json`. | [MCP server README](https://github.com/mailgun/mailgun-mcp-server#claude-desktop), [steps](#claude-desktop) |
| Codex | To look up the Mailgun API and write integration code: the docs-only plugin in this repo (`plugins/mailgun-codex`). It has no access to your Mailgun account. To work with your Mailgun account: the MCP server's Codex config. | [steps](#codex), [MCP server Codex config](https://github.com/mailgun/mailgun-mcp-server#codex) |
| ChatGPT | Account tools are not supported yet. ChatGPT needs a remote MCP server, and the Mailgun server runs locally. To look up the Mailgun API, you can add the hosted Mailgun Docs MCP (`https://documentation.mailgun.com/mcp`, no API key) as a custom connector on plans that support custom MCP connectors. | [Custom MCP connectors](https://help.openai.com/en/articles/12584461-developer-mode-apps-and-full-mcp-connectors-in-chatgpt-beta) |
| VS Code (GitHub Copilot), Windsurf, other MCP clients | Add the MCP server to your client's MCP config. | [Installation](https://github.com/mailgun/mailgun-mcp-server#installation) |

See [docs/platform-support.md](docs/platform-support.md) for the detailed package matrix.

## How It Works

- `shared/` is the canonical source for Mailgun skills, reusable rules, setup docs, example prompts, and examples.
- `plugins/mailgun-cursor`, `plugins/mailgun-claude`, and `plugins/mailgun-gemini` contain platform manifests and generated copies of shared content.
- `scripts/sync-shared.mjs` copies shared content into each platform package.
- `scripts/validate.mjs` checks manifests, referenced files, skill frontmatter, MCP version pinning, and required docs.
- CI runs sync drift checks and validation on every push and pull request.

## CI and Publication

GitHub Actions is enabled for this repository:

- `Validate` runs on pushes and pull requests to `main`, and builds the release archives so packaging breaks show up in review.
- `Release` runs when a `v*` tag is pushed. It validates the tag against the package version, runs the Claude plugin validator and the Gemini validator, and creates a [GitHub Release](https://github.com/mailgun/mailgun-plugins/releases) with the Gemini archives and a `SHA256SUMS` file.
- `Publish Gemini Extension Branch` builds `plugins/mailgun-gemini` and publishes it to the `gemini-extension` branch when Gemini package files change on `main`, and on every release.

## MCP Server Compatibility

This repo currently pins plugin MCP startup commands to:

```bash
npx -y @mailgun/mcp-server@2.4.0
```

Environment variables the server reads:

- `MAILGUN_API_KEY`: Mailgun API key. Required.
- `MAILGUN_API_REGION`: optional, `us` or `eu`. The packaged configs omit it and the server defaults to `us`.
- `MAILGUN_MCP_TAGS`: optional. Limits which tools the server loads. The packaged configs omit it and expose all tools. For the accepted values, see [tag filtering](https://github.com/mailgun/mailgun-mcp-server#tag-filtering).

The server runs with `npx`, so it needs Node.js 20.20.2 or later. See [Set up your API key, region and tags](#set-up-your-api-key-region-and-tags) for how to set these per platform.

## Install

### Grok Build (formerly Cursor)

Install the [Mailgun plugin](https://cursor.com/marketplace/sinch/mailgun-cursor) from the Marketplace. As an alternative, add this repository as a marketplace source and install `mailgun-cursor`.

For a step-by-step walkthrough, see [Get Started with Mailgun MCP and Skills in Cursor Marketplace](https://help.mailgun.com/hc/en-us/articles/56851546909979-Get-Started-with-Mailgun-MCP-and-Skills-in-Cursor-Marketplace).

The package name `mailgun-cursor` and the `.cursor-plugin/` folder keep the Cursor name. The package includes:

- Mailgun MCP config at `plugins/mailgun-cursor/mcp.json`.
- Mailgun skills, including Inspect email preflight for Email Preview QA on rendered HTML.
- Safety rules in `plugins/mailgun-cursor/rules`.
- Commands for domain health, bounces, DNS, suppressions, templates, email preview QA, and reporting across domains.

### Claude Code

```text
/plugin marketplace add mailgun/mailgun-plugins
/plugin install mailgun-claude@mailgun
```

The marketplace is named `mailgun` and lists the plugin `mailgun-claude` (see `.claude-plugin/marketplace.json`). The package includes a `.mcp.json` file, the shared Mailgun skills, and Claude compatible commands. Set `MAILGUN_API_KEY` before you start Claude Code; see [API key, region and tags](#set-up-your-api-key-region-and-tags).

### Gemini CLI

Install the generated Gemini extension branch:

```bash
gemini extensions install https://github.com/mailgun/mailgun-plugins --ref gemini-extension
```

The source package is under `plugins/mailgun-gemini` and includes `gemini-extension.json`, skills, and TOML commands. Gemini requires `gemini-extension.json` at the repository root, so GitHub Actions publishes the `gemini-extension` branch from that package.

### Claude Desktop

This repo doesn't package a Claude Desktop install for now. To use Mailgun in Claude Desktop, add the MCP server to `claude_desktop_config.json` by following the [Claude Desktop section of the MCP server README](https://github.com/mailgun/mailgun-mcp-server#claude-desktop). That section also explains where to put your API key.

### Codex

Codex has two paths, depending on the job.

**Look up the Mailgun API and write integration code.** Add this repository as a Codex plugin marketplace, then install `mailgun-codex`:

```bash
codex plugin marketplace add mailgun/mailgun-plugins
codex plugin add mailgun-codex@mailgun
```

This plugin connects to the hosted [Mailgun Docs MCP](https://documentation.mailgun.com/mcp) instead of `@mailgun/mcp-server`. It covers API reference and integration code only. It needs no API key and cannot read or change a Mailgun account.

**Work with your Mailgun account.** Use the Codex config in the [MCP server README](https://github.com/mailgun/mailgun-mcp-server#codex). That runs the local MCP server with your API key.

## Set up your API key, region and tags

Use a Mailgun API key scoped to what you need, such as a domain sending key if the agent only sends email. See [API key permissions](https://github.com/mailgun/mailgun-mcp-server#api-key-permissions). Never paste a key into a chat with an agent. Create keys in your [Mailgun API security settings](https://app.mailgun.com/settings/api_security).

EU accounts need `MAILGUN_API_REGION=eu`. To expose fewer tools, set `MAILGUN_MCP_TAGS` (see [tag filtering](https://github.com/mailgun/mailgun-mcp-server#tag-filtering)). Steps differ by platform:

| Platform | API key | Region and tags |
| --- | --- | --- |
| Grok Build (formerly Cursor) | Enter it in the plugin configuration, as in the [Help Center walkthrough](https://help.mailgun.com/hc/en-us/articles/56851546909979-Get-Started-with-Mailgun-MCP-and-Skills-in-Cursor-Marketplace). | Not supported on the plugin, because plugin-managed MCP config is read-only. To set them, use the [standalone config](https://github.com/mailgun/mailgun-mcp-server#grok-build-formerly-cursor) in `~/.cursor/mcp.json` instead. That runs the server without this plugin's skills. |
| Claude Code | The plugin reads `MAILGUN_API_KEY` from Claude Code's environment. Export it in your shell before you start Claude Code, or add it to the `env` block of `~/.claude/settings.json`. Then restart Claude Code. | Set `MAILGUN_API_REGION` or `MAILGUN_MCP_TAGS` the same way. |
| Gemini CLI | Gemini prompts for the key when you install and stores it in your system keychain. To change it, run `gemini extensions config mailgun-gemini MAILGUN_API_KEY`. | Not supported on the extension: Gemini doesn't pass other shell variables to extensions, and the extension declares only the key. To set them, define a `mailgun` server in `~/.gemini/settings.json` using the [standalone config](https://github.com/mailgun/mailgun-mcp-server#gemini-cli) plus the variables you need. A server in `settings.json` takes precedence over the extension's server of the same name. |
| Claude Desktop | Follow the [MCP server README](https://github.com/mailgun/mailgun-mcp-server#claude-desktop). | Same section. |
| Codex plugin | None needed. | Not applicable. |
| Codex with account tools | Follow the [MCP server README](https://github.com/mailgun/mailgun-mcp-server#codex). | Same section. |

## What the tools can do

The tools come from `@mailgun/mcp-server` and are grouped by Mailgun product:

- **Send**: send email, manage domains and DNS checks, tracking, webhooks, routes, mailing lists and templates, query analytics and logs, and view suppressions and IPs.
- **Validate**: check a single email address before you send to it.
- **Optimize**: read the results of an inbox placement test.
- **Inspect**: run Email Preview QA on rendered HTML and read the results.

Most tools only read data, and none delete anything. Some send email, create or update account resources, trigger a check, or use quota (for example, Email Preview QA uses preview quota, and each address validation counts against your plan). Your agent app may ask you to approve those calls. See the full list in [Tools that change your account](https://github.com/mailgun/mailgun-mcp-server#tools-that-change-your-account), and how to load fewer tools in [tag filtering](https://github.com/mailgun/mailgun-mcp-server#tag-filtering).

## Updating

| Platform | How to update |
| --- | --- |
| Claude Code | Run `claude plugin update mailgun-claude@mailgun` in your shell, or open `/plugin`, go to **Installed** and select **Update now**. Then run `/reload-plugins` or restart. Marketplaces you add can also auto-update; turn that on in the **Marketplaces** tab of `/plugin`. |
| Gemini CLI | Run `gemini extensions update mailgun-gemini`, or `gemini extensions update --all`. Install with `--auto-update` to update automatically. |
| Grok Build (formerly Cursor), Codex | Not documented here yet. Use the platform's plugin manager. |

Each plugin release pins one MCP server version, so updating the plugin is how you get a newer server.

## Local Development

```bash
npm run sync
npm test
```

`npm test` runs `check:sync`, `validate`, and `build`. `npm run build` writes the Gemini archives and `SHA256SUMS` to `dist/release/`. The Claude Code, Cursor and Codex plugins install from marketplaces and have no archive. With the Claude Code CLI installed, `npm run validate:claude` runs Claude's plugin validator.

To verify the MCP server tag list from npm:

```bash
npm run mcp:tags
```

To test against a local server checkout, build `../mailgun-mcp-server`, then use the local override pattern in [shared/docs/setup.md](shared/docs/setup.md).

## Release

1. Run `npm run bump <version>`, which updates every package and plugin manifest version (Codex included), and move the `Unreleased` entries in `CHANGELOG.md` under that version.
2. Run `npm test`, open a pull request, and merge it.
3. Tag the merge commit `v<version>` and push the tag. The `Release` workflow builds the archives, creates the GitHub Release, and updates the `gemini-extension` branch.
4. Refresh platform marketplace listings.

See [docs/release-process.md](docs/release-process.md) for details.

## Troubleshooting

- Node.js not installed: the MCP server runs with `npx` and needs Node.js 20.20.2 or later. Install it from [nodejs.org](https://nodejs.org), check with `node --version`, and restart your agent app.
- Missing API key: set the key as described in [Set up your API key, region and tags](#set-up-your-api-key-region-and-tags), then restart the agent app. Claude Code reads `MAILGUN_API_KEY` from its environment, so a key exported after Claude Code started isn't picked up.
- Authorization errors: confirm the key is active in your Mailgun API security settings and has access to the domain or action you asked for.
- Wrong region: EU accounts need `MAILGUN_API_REGION=eu`. On Claude Code, set it in the environment. On Grok Build and Gemini CLI, the plugin or extension can't set it; use the standalone config described [above](#set-up-your-api-key-region-and-tags).
- Too many tools: set `MAILGUN_MCP_TAGS` to a narrower subset using the same platform steps as region.
- Local server testing: build the MCP server first, then point the platform MCP config at `dist/mailgun-mcp.js`. See [shared/docs/setup.md](shared/docs/setup.md).
