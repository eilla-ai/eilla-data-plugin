# Installing Eilla Data for OpenCode

Eilla Data is a remote MCP server at `https://data.eilla.ai/mcp`. It signs in with OAuth: there's no API key, so don't
ask for one.

## Prerequisites

- [OpenCode](https://opencode.ai) installed

## Installation

1. Add the server:

   ```bash
   opencode mcp add eilla-data --url https://data.eilla.ai/mcp
   ```

   Or add it to `opencode.json` (or `opencode.jsonc`) yourself:

   ```json
   {
     "$schema": "https://opencode.ai/config.json",
     "mcp": {
       "servers": {
         "eilla-data": { "type": "remote", "url": "https://data.eilla.ai/mcp" }
       }
     }
   }
   ```

2. Start the sign-in:

   ```bash
   opencode mcp auth eilla-data
   ```

   The person signs in with their free Eilla Data account and agrees to the terms themselves. Give them the link, but
   don't open it or sign in for them, and keep any token out of the chat.

3. Check it's connected with `opencode mcp list`, then ask something like "Which buyers made the most legal tech
   acquisitions in 2025?"
