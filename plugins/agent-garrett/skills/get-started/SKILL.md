---
name: get-started
description: Set up Agent Garrett in Codex or troubleshoot a missing server, failed sign-in, paid plan requirement or workspace selection.
---

# Connect Agent Garrett

Check the connection with `garrett_profile` on the plugin's `agent-garrett` server. This check needs no investigation, research chat or target contact. If it succeeds, confirm the connection without echoing an email, account ID or workspace ID. Do not infer Advanced tooling, Daybreak access or authorization for a target from a successful profile check.

## Resolve the first missing step

- **Server missing.** Check that `agent-garrett@garrett` is installed and enabled. In the CLI, use `codex plugin list --marketplace garrett` and `codex mcp list`. Start a fresh session after installation. If a managed workspace blocks the plugin, refer the user to its administrator.
- **Sign-in required or approval expired.** Run `codex mcp login agent-garrett` in the CLI or use the connection prompt. The user signs in on Agent Garrett's page, checks the client and workspace, and selects **Allow access**. Never collect passwords, callback URLs, tokens or verification codes in the conversation.
- **Payment required.** The public plugin requires an active paid Agent, Security or Max plan. A trial or Chat-only plan does not qualify. The user can review **Choose a plan** in the Garrett dashboard. Never purchase or change a plan on their behalf.
- **No ready workspace.** Under **Connections**, the user can select a ready workspace or create one and wait for it to become ready. Each grant covers one workspace. To revoke a grant, disconnect it on that page.
- **Advanced tooling required.** Follow the `agent-garrett:advanced-tooling` skill. Reconnecting or changing the Daybreak setting will not change Garrett permissions.

Retry the profile check after the user completes the missing step. If it still fails, give the redacted error and the next relevant step. Never use another account or a private endpoint as a fallback.

## Daybreak in Codex

OpenAI manages Daybreak Red and Blue separately. For approved users, check `/daybreak` inside the CLI or the Advanced model picker on desktop. Refer missing access to the workspace administrator or OpenAI. Installing this plugin does not enable Daybreak or select a model.
