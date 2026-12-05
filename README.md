# AppScend MCP server

Publish your iOS app from your coding agent: see what Apple would reject, set up App Store Connect (in-app purchases,
subscriptions, screenshots, review notes), test the app the way App Review does, submit it, and answer a rejection.

AppScend is a **remote** MCP server (Streamable HTTP, OAuth sign-in in the browser). There is nothing to install or run:

```
https://api.appscend.ai/mcp
```

## Add it to your agent

- **Cline:** MCP Servers → Remote Servers → name `AppScend`, URL `https://api.appscend.ai/mcp`. Agents that install it
  themselves: follow [llms-install.md](llms-install.md).
- **Gemini CLI:**

  ```bash
  gemini extensions install https://github.com/appscend-ai/appscend-mcp
  ```

- **Claude Code, Codex, Cursor, VS Code and others:** the steps for each agent are at https://appscend.ai/mcp. On a Mac,
  `npx appscend agents` adds it to every coding agent it finds, showing each change and asking first.

The first time your agent uses AppScend, your browser opens to sign in. The work runs on your own Mac: run
`npx appscend` in your app's folder once to link it (Expo, React Native, Flutter and Swift apps).

Then ask, for example:

- "Will my app get rejected? Check it before I submit."
- "Apple rejected my app under Guideline 2.1. What do I do?"
- "What should I do next to get my app approved?"

Anything that publishes or spends asks you first. Keys and passwords are typed on your Mac or on appscend.ai, never
given to the agent.

## More

- Website: https://appscend.ai
- Support: support@appscend.ai
