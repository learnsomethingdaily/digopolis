# Digopolis MCP server

Real museum artifacts: search archaeology finds, artifact of the week and a calm dig game.

Digopolis (https://digopolis.com) is free to use. This is its public, read only [Model Context Protocol](https://modelcontextprotocol.io) server. No account, no API key and no sign-in.

**Server URL:** `https://digopolis.com/mcp` (Streamable HTTP)

## Tools

- `search_artifacts`: Search real excavated objects, sites, cultures and archaeology words
- `artifact_of_the_week`: Artifact of the week
- `archaeology_game`: Free archaeology game in the browser

Every answer is a short summary with a link to the full page on Digopolis.

## Add it to your AI assistant

- **Claude** (claude.ai, Desktop): Settings, Connectors, Add custom connector, paste `https://digopolis.com/mcp`.
- **Claude Code:** `claude mcp add --transport http digopolis https://digopolis.com/mcp`
- **ChatGPT:** Settings, Apps and Connectors, Advanced, Developer mode, then Create, paste `https://digopolis.com/mcp` (no authentication).
- **Gemini CLI:** `gemini extensions install https://github.com/learnsomethingdaily/digopolis`
- **Cursor:** add to `~/.cursor/mcp.json`:
  ```json
  { "mcpServers": { "digopolis": { "url": "https://digopolis.com/mcp" } } }
  ```
- **VS Code (GitHub Copilot):** add to `.vscode/mcp.json`:
  ```json
  { "servers": { "digopolis": { "type": "http", "url": "https://digopolis.com/mcp" } } }
  ```
- **Any other MCP client:** use `https://digopolis.com/mcp` as a Streamable HTTP server.

Also listed in the official MCP Registry as `com.digopolis/digopolis`.

## Privacy

The server is read only and keeps no conversation data. See https://digopolis.com/privacy.

## Support

https://digopolis.com/contact
