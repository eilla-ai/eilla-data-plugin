# Eilla Data

Funding rounds, acquisitions and valuation multiples for private tech companies across 48 sectors, from fintech and
legal tech to climate and cybersecurity, from public sources. Ask who raised, who bought whom, which investors and
buyers are most active, and what deals were valued at. Every answer links to the deal on
[Eilla Data](https://data.eilla.ai) and its public source.

## What's in this plugin

One remote MCP server, `eilla-data`, at `https://data.eilla.ai/mcp` (`mcp.json`). Its tools only read data.

## Install

There's no API key: each assistant asks you to sign in with a free Eilla Data account the first time.

**Cursor (Grok Build)**: install this plugin from the Marketplace, or choose Add to Grok Build on
[its directory page](https://grok-build.directory/plugins/eilla-data).

**Claude**: open [Eilla Data in Claude's connector directory](https://claude.ai/directory/eilla-data) and choose Connect.

**Claude Code**:

```bash
claude mcp add --transport http --scope user eilla-data https://data.eilla.ai/mcp
```

Then type `/mcp` to sign in.

**VS Code**: add this to your `mcp.json`:

```json
{
  "servers": {
    "eilla-data": { "type": "http", "url": "https://data.eilla.ai/mcp" }
  }
}
```

**ChatGPT and any other MCP client**: add a remote MCP server with this address, then sign in:

```
https://data.eilla.ai/mcp
```

Step-by-step for each assistant: https://data.eilla.ai/#mcp

## Try asking

- Which buyers made the most legal tech acquisitions in 2025?
- What are typical revenue multiples for fintech deals?
- Which investors back the most climate tech companies?

## Links

- Eilla Data: https://data.eilla.ai
- Connect other assistants: https://data.eilla.ai/#mcp
- Privacy: https://data.eilla.ai/privacy
- Terms: https://data.eilla.ai/terms
