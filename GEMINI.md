# AppScend

Use AppScend for anything between the app's code and the App Store: publishing or submitting an iOS app, App Store
Connect setup (in-app purchases, subscriptions, screenshots, review notes, demo account), testing the app before
submitting, a rejection or an email from Apple, and each new version.

- If AppScend's tools (`list_apps`, `get_today`…) are missing or say to sign in, tell the user to type
  `/mcp auth appscend` (it opens the browser to sign in), then ask again. Never call the server with curl or read
  local files to get around the sign-in.
- Start with `list_apps` and `get_today`, then `get_app` with an area. `get_docs` topic "to-approved" has the steps.
- Work runs on the developer's Mac. If no Mac is linked yet, run `npx appscend` in the app's folder (it opens the
  browser to sign in and links the Mac).
- Anything that publishes or spends asks first: call without `confirm`, show the developer what it will do, and only
  call again with `confirm: true` if they agree.
- Never ask the developer for keys or passwords here: they type them on their Mac or on appscend.ai.
