# Eilla Data

Eilla Data gives your AI assistant tech funding and M&A data: funding rounds, acquisitions and valuation multiples for
private tech companies across 48 sectors, from fintech and legal tech to climate and cybersecurity. It all comes from
public sources, and every answer links to the deal on [Eilla Data](https://data.eilla.ai) and its source.

## Table of Contents

- [How it works](#how-it-works)
- [Installation](#installation)
- [Try asking](#try-asking)
- [What's inside](#whats-inside)
- [Links](#links)

## How it works

Eilla Data is a remote MCP server at `https://data.eilla.ai/mcp`. You add it to your assistant once, sign in with a free
Eilla Data account, and then ask in plain words. Your assistant picks the right tool, and the answer comes back with the
figures, the deals behind them and links to check each one.

There's no API key to copy anywhere: each assistant opens the Eilla Data sign-in the first time you use it.

## Installation

Installation differs by assistant. If you use more than one, add Eilla Data to each of them.

### Claude

- Open Eilla Data in Claude's connector directory and choose **Connect**:

```text
https://claude.ai/directory/eilla-data
```

### ChatGPT

Custom MCP servers are on ChatGPT on the web, for Business, Enterprise and Edu workspaces.

- Go to **Plugins**, choose **+**, then **Add custom MCP server**.
- Paste this address, choose **Create as a plugin**, then sign in:

```text
https://data.eilla.ai/mcp
```

### Claude Code

- Add the server:

```bash
claude mcp add --transport http --scope user eilla-data https://data.eilla.ai/mcp
```

- Then type `/mcp` in Claude Code to sign in.

### Codex

- Add the server:

```bash
codex mcp add eilla-data --url https://data.eilla.ai/mcp
```

- Sign in:

```bash
codex mcp login eilla-data
```

### Cursor (Grok Build)

- Install this plugin from the Cursor Marketplace, or choose **Add to Grok Build** on
  [its directory page](https://grok-build.directory/plugins/eilla-data).
- Or add it to `~/.cursor/mcp.json` yourself:

```json
{
  "mcpServers": {
    "eilla-data": { "url": "https://data.eilla.ai/mcp" }
  }
}
```

### Grok Build CLI

- Add the server:

```bash
grok mcp add --transport http eilla-data https://data.eilla.ai/mcp
```

- It opens the sign-in in your browser the first time you use it. You can also type `/mcps` and press `i` on
  `eilla-data`.

### Antigravity

- Add the server:

```bash
agy mcp add --type http eilla-data https://data.eilla.ai/mcp
```

- Then type `/mcp`, pick `eilla-data` and choose **Authenticate**.
- In the app: **Plugins → Installed → MCP Servers → + → Custom**, paste the address, then **Authenticate**.

### OpenCode

- Add the server:

```bash
opencode mcp add eilla-data --url https://data.eilla.ai/mcp
```

- Sign in:

```bash
opencode mcp auth eilla-data
```

### Any other MCP client

- Add a remote MCP server (Streamable HTTP) with this address, then sign in when it asks:

```text
https://data.eilla.ai/mcp
```

Step-by-step help for each assistant is also on [data.eilla.ai](https://data.eilla.ai/#mcp).

## Try asking

- Which buyers made the most legal tech acquisitions in 2025?
- What are typical revenue multiples for fintech deals?
- Which investors back the most climate tech companies?
- What were the largest cybersecurity funding rounds this year?

## What's inside

This repository is the plugin for Cursor (Grok Build). It holds no code, only:

- `.cursor-plugin/plugin.json`: the plugin's name, description and logo.
- `mcp.json`: the one MCP server, `eilla-data`, at `https://data.eilla.ai/mcp`.
- `assets/logo.svg`: the Eilla logo.

Every Eilla Data tool only reads data: none of them changes anything.

## Links

- Eilla Data: https://data.eilla.ai
- Connect your assistant: https://data.eilla.ai/#mcp
- Privacy: https://data.eilla.ai/privacy
- Terms: https://data.eilla.ai/terms
