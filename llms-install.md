# Installing AppScend's MCP server (for AI agents such as Cline)

AppScend is a **remote** MCP server. There is nothing to clone, build or run, no API key, and **no file to create in
the user's project or workspace.**

## Do this

1. Open **your own** MCP settings file: the one your instructions already name, outside the workspace. For Cline it is
   the `cline_mcp_settings.json` that Cline manages, for example:

   - macOS / Linux: `~/.cline/data/settings/cline_mcp_settings.json`
   - VS Code extension storage: `.../globalStorage/saoudrizwan.claude-dev/settings/cline_mcp_settings.json`

   Use the exact path from your own system instructions. **Never create a new `cline_mcp_settings.json` (or `mcp.json`,
   `.mcp.json`, `server.json`) in the current working directory.** If you can't find your settings file, stop and ask
   the user to add the server in MCP Servers → Remote Servers instead.

2. Add this entry inside its `mcpServers` object, keeping every server that is already there:

   ```json
   "appscend": {
     "type": "streamableHttp",
     "url": "https://api.appscend.ai/mcp"
   }
   ```

3. Tell the user it's added. The tools appear once the MCP server list reloads (in Cline, start a new task if they
   don't show yet). The first call, for example `list_apps`, opens the browser so the user signs in to AppScend and
   approves the connection (OAuth).

## Don't

- Don't write any file into the user's project. The files in this repository describe AppScend for agents; they are
  not meant to be copied.
- Don't ask the user for a password, App Store Connect key or token in chat. Keys are typed on their Mac or on
  appscend.ai, never given to the agent.

## Optional: the Mac

Reading apps, findings and guides works right away. Work that runs on the user's Mac (scans, fixes on branches,
Simulator test runs, uploads and submitting) needs it linked once: the user runs `npx appscend` in the app's folder.

## Check it worked

In a new task, ask: "List my AppScend apps." The answer comes from the `list_apps` tool, with the user's apps.
