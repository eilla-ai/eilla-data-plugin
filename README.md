# Eilla Data

Eilla Data gives your AI assistant tech funding and M&A data: funding rounds, acquisitions and valuation multiples for
private tech companies across 48 sectors, from fintech and legal tech to climate and cybersecurity. It all comes from
public sources, and every answer links to the deal on [Eilla Data](https://data.eilla.ai) and its source.

## Table of Contents

- [What it is](#what-it-is)
- [Example prompts](#example-prompts)
- [Installation](#installation)
- [What's inside](#whats-inside)
- [Links](#links)

## What it is

Eilla Data is a remote MCP server at `https://data.eilla.ai/mcp`, built on the same data as
[data.eilla.ai](https://data.eilla.ai). Once it's added to your assistant, you can ask about:

- **Funding rounds**: who raised, how much, at which stage, and who led.
- **Acquisitions**: who bought whom, and which buyers are most active.
- **Valuations**: revenue and other multiples by sector and year.
- **Companies, investors and buyers**: counts, rankings and the deals behind them.

You add it once, sign in with a free Eilla Data account, then ask in plain words. Your assistant picks the right tool,
and the answer comes back with the figures, the deals behind them and links to check each one. There's no API key to
copy anywhere, and every tool only reads data.

## Example prompts

**Funding**

- Which legal tech companies raised a Series B in Europe in 2025?
- What were the largest cybersecurity funding rounds this year?
- How much did climate tech companies raise each year since 2021?

**M&A**

- Which buyers made the most legal tech acquisitions in 2025?
- What did Clio acquire, and when?
- Show me recent fintech acquisitions in the UK.

**Valuations**

- What are typical revenue multiples for fintech deals?
- How have developer tools acquisition multiples changed since 2021?

**Investors**

- Which investors back the most climate tech companies?
- Who led the most AI rounds in 2025?

## Installation

Installation differs by assistant. If you use more than one, add Eilla Data to each of them. Every one asks you to
sign in with a free Eilla Data account the first time.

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

<details>
<summary>Claude Code plugin</summary>

Run this inside Claude Code:

```
/plugin install eilla-data --marketplace eilla-ai/eilla-data-plugin
```

On older versions, add the marketplace first:

```
/plugin marketplace add eilla-ai/eilla-data-plugin
/plugin install eilla-data@eilla-data
```

Then type `/mcp` to sign in. Or skip the plugin and add the server alone:

```bash
claude mcp add --transport http --scope user eilla-data https://data.eilla.ai/mcp
```

</details>

<details>
<summary>Codex plugin</summary>

```bash
codex plugin marketplace add eilla-ai/eilla-data-plugin
codex plugin add eilla-data@eilla-data
```

Start a new Codex session afterwards. Or add the server alone and sign in:

```bash
codex mcp add eilla-data --url https://data.eilla.ai/mcp
codex mcp login eilla-data
```

</details>

<details>
<summary>Cursor (Grok Build)</summary>

Install Eilla Data from the Cursor Marketplace, or choose **Add to Grok Build** on
[its directory page](https://grok-build.directory/plugins/eilla-data). Or add it to `~/.cursor/mcp.json` yourself:

```json
{
  "mcpServers": {
    "eilla-data": { "url": "https://data.eilla.ai/mcp" }
  }
}
```

</details>

<details>
<summary>Grok Build CLI</summary>

```bash
grok mcp add --transport http eilla-data https://data.eilla.ai/mcp
```

It opens the sign-in in your browser the first time you use it. You can also type `/mcps` and press `i` on `eilla-data`.

</details>

<details>
<summary>Gemini CLI extension</summary>

```bash
gemini extensions install https://github.com/eilla-ai/eilla-data-plugin
```

`gemini extensions update eilla-data` upgrades it later.

</details>

<details>
<summary>Antigravity plugin</summary>

```bash
agy plugin install https://github.com/eilla-ai/eilla-data-plugin
```

Then type `/mcp`, pick the Eilla Data server and choose **Authenticate**. Or add the server alone:

```bash
agy mcp add --type http eilla-data https://data.eilla.ai/mcp
```

</details>

<details>
<summary>OpenCode</summary>

Tell OpenCode:

```text
Fetch and follow instructions from https://raw.githubusercontent.com/eilla-ai/eilla-data-plugin/main/.opencode/INSTALL.md
```

Or run it yourself:

```bash
opencode mcp add eilla-data --url https://data.eilla.ai/mcp
opencode mcp auth eilla-data
```

</details>

<details>
<summary>Any other MCP client</summary>

Add a remote MCP server (Streamable HTTP) with this address, then sign in when it asks:

```text
https://data.eilla.ai/mcp
```

</details>

Step-by-step help for each assistant is also on [data.eilla.ai](https://data.eilla.ai/#mcp).

## What's inside

This repository holds no code: only the files each assistant reads to add the Eilla Data MCP server,
`https://data.eilla.ai/mcp`.

- `.claude-plugin/`: the Claude Code plugin and its marketplace.
- `.codex-plugin/` and `.agents/plugins/marketplace.json`: the Codex plugin and its marketplace.
- `.mcp.json`: the server, as Claude Code and Codex read it.
- `.cursor-plugin/plugin.json` and `mcp.json`: the Cursor (Grok Build) plugin and its server.
- `gemini-extension.json`: the Gemini CLI extension.
- `.antigravity-plugin/plugin.json` and `mcp_config.json`: the Antigravity plugin and its server.
- `.opencode/INSTALL.md`: the steps OpenCode follows to add the server.
- `assets/`: the Eilla logo.

Every Eilla Data tool only reads data: none of them changes anything.

## Links

- Eilla Data: https://data.eilla.ai
- Connect your assistant: https://data.eilla.ai/#mcp
- Privacy: https://data.eilla.ai/privacy
- Terms: https://data.eilla.ai/terms
