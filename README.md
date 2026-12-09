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
- "My app has been stuck in Waiting for Review for 5 days."
- "My subscription says Missing Metadata. Fix it."
- "I built my app with Claude Code. Put it on the App Store."

## What it handles

Before you submit, it checks the code, your App Store Connect setup and the running app for what Apple would reject,
ranked by how likely Apple is to care, with the guideline and the fix, and your coding agent fixes each one. It
catches the common rejections: a missing privacy manifest (ITMS-91061), Sign in with Apple, account deletion
(5.1.1(v)), permission prompts and App Tracking Transparency, App Privacy answers that don't match your SDKs, a
paywall missing its terms or leading with the wrong price (3.1.2), Restore Purchases that does nothing, iPad layouts,
crashes, thin web wrappers (4.2), template or copycat apps (4.3), user-generated content without reporting (1.2),
and metadata or screenshots Apple won't accept (2.3).

It sets up App Store Connect: in-app purchases and subscriptions (RevenueCat too), including ones stuck on Missing
Metadata or Developer Action Needed, screenshots, age rating, export compliance, App Privacy, review notes and a demo
account so the reviewer can sign in.

It tests the app in the Simulator the way App Review does (permissions, buying, Restore Purchases, deleting the
account) and reads your TestFlight feedback.

It gets the build uploaded (from your Mac, Xcode or eas submit), writes What's New, submits, and can release in
phases. Stuck in Waiting for Review? It tells you when a review is slower than usual, what to check, and drafts the
expedite request you send to Apple.

Rejected? Paste Apple's message (Guideline 2.1 Information Needed, 2.3, 3.1.1, 3.1.2, 4.3, 5.1.1…) and it matches it
to fixes and drafts your reply to App Review.

For Expo, React Native, Flutter and Swift apps, including apps built with Claude Code, Cursor, Rork or Bolt.

Anything that publishes or spends asks you first. Keys and passwords are typed on your Mac or on appscend.ai, never
given to the agent.

## More

- Website: https://appscend.ai
- Support: support@appscend.ai
