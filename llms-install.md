# Installing AppScend's MCP server (for AI agents such as Cline)

AppScend is a **remote** MCP server. There is nothing to clone, build or run, and no API key to set.

## Do this

1. Add one remote server to **your own MCP settings** (in Cline: `cline_mcp_settings.json`, or MCP Servers → Remote
   Servers):

   ```json
   {
     "mcpServers": {
       "appscend": {
         "type": "streamableHttp",
         "url": "https://api.appscend.ai/mcp"
       }
     }
   }
   ```

2. Call any AppScend tool, for example `list_apps`. The first call opens the browser so the developer signs in to
   AppScend and approves the connection (OAuth). After that the tools work.

## Don't

- Don't create `mcp.json`, `.mcp.json`, `server.json` or any other file in the developer's open project. Those files in
  this repository are for other agents' plugin systems, not for the developer's code.
- Don't ask the developer for a password, App Store Connect key or token in chat. Keys are typed on their Mac or on
  appscend.ai, never given to the agent.

## Optional: the Mac

Reading apps, findings and guides works right away. Work that runs on the developer's Mac (scans, fixes on branches,
Simulator test runs, uploads and submitting) needs it linked once: the developer runs `npx appscend` in the app's
folder.

## Check it worked

Ask: "List my AppScend apps." The answer comes from the `list_apps` tool, with the developer's apps.
