# Agent Garrett

The official Agent Garrett plugin for ChatGPT and Claude. Connect the full customer MCP toolset to your own Garrett workspace: threat intelligence, indicators, forensic analysis, authorized investigations, saved research, and runtime tools.

**An Agent Garrett account, an active paid Agent, Security, or Max plan, and a ready workspace are required.** A Chat-only plan, trial, or developer access does not grant access to this public plugin. Installing the package does not activate or purchase a subscription.

## What you need

Agent Garrett is a hosted, paid service, and this plugin is the connection to it. Before any tool works you need all of these:

1. **An Agent Garrett account.** Sign in or create one at [agent.garrettstimpson.ca/login](https://agent.garrettstimpson.ca/login).
2. **A paid subscription.** Choose Agent, Security, or Max under [Choose a plan](https://agent.garrettstimpson.ca/dashboard#choose-plan). The price and renewal terms are shown there and at checkout.
3. **A ready workspace.** Create one under [Connections](https://agent.garrettstimpson.ca/connections) if none is listed.
4. **Your approval of the connection.** You sign in from your AI app and allow access to one workspace.

Direct tool calls need one more thing: **Advanced tooling approval**. Every account is Standard until Agent Garrett's operator approves an application and a signed agreement, and a higher plan does not grant it. A Standard account reaches Garrett research chat, its saved research chats, and its own work receipts through this plugin. Apply under [Plan & settings](https://agent.garrettstimpson.ca/dashboard#advanced-tooling-panel), and read [who Advanced tooling is for](https://garrettstimpson.ca/posts/2026/12/12/who-agent-garrett-advanced-tooling-is-for/).

In Claude, ask "help me get started with Agent Garrett" or run `/agent-garrett:get-started`. Claude checks which of these steps you have done and walks you through the rest.

## Connect

When the directory listing is available, install Agent Garrett in ChatGPT or Claude and choose **Connect**. Sign in at Agent Garrett, choose your workspace, and approve the connection.

In Claude Code, run `/mcp`, choose `agent-garrett`, and start authentication. Your browser opens the same Agent Garrett sign-in and approval page.

For a custom remote MCP connector, use:

```text
https://api.garrettstimpson.ca/plugins/mcp
```

Choose Streamable HTTP and OAuth. Dynamic Client Registration and authorization code with PKCE are supported. You supply your own account authorization during connection; no shared credential or developer account is bundled in this repository.

The portable `plugin.json` and `mcp.json` configure ChatGPT and Codex. The `.claude-plugin/plugin.json` and `.mcp.json` configure Claude, and the `skills` folder holds the Claude skills. The `claude` branch of this repository holds only the Claude files, and Claude's plugin directory reads that branch. There is no local executable, install script, lifecycle hook, or prerequisite plugin.

## Claude skills

- `/agent-garrett:get-started` checks your account, subscription, workspace and connection, and walks you through any step that is missing.
- `/agent-garrett:advanced-tooling` explains Standard and Advanced tooling and how to apply.
- `/agent-garrett:security-research` guides vulnerability lookups, indicator triage, forensic analysis and authorized investigations.

Goal skills are standing goals. Claude keeps working one until you tell it to stop or no authorized path is left:

- `/agent-garrett:malware-hunter` dissects malware and phishing kits, reconstructs delivery and exfiltration chains, and connects campaign infrastructure.
- `/agent-garrett:phishing-hunter` finds and investigates active phishing campaigns, and prepares reports for you to send.
- `/agent-garrett:malvertising-hunter` captures marked search ads without clicking them, and follows the chain from ad to landing page to payload.
- `/agent-garrett:dark-web-watch` monitors onion sources, ransomware claims and breach claims, and verifies a claim before repeating it.
- `/agent-garrett:red-team` works an authorized engagement from the attacker's side, inside the scope and rules you state.
- `/agent-garrett:blue-team` works alerts, incidents and exploited vulnerabilities for the systems you defend.

Every goal skill directs Claude to do all of its work inside your Agent Garrett workspace, through this connection. Commands run only inside the workspace's container, and samples and evidence stay in its private vault. Claude is told to run, open and save nothing on your computer for these goals.

Most goal steps need Advanced tooling. Much of `blue-team` also runs on a Standard account.

Claude also loads these on its own when a request matches.

## Examples

- “Extract the indicators from this text: suspicious.example and 192.0.2.10. Do not contact them.”
- “Decode this base64 text: SGVsbG8sIEdhcnJldHQh.”
- “Calculate the CVSS v3.1 base score for CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H.”
- “Calculate the network and broadcast addresses for 192.0.2.17/24 without scanning it.”
- “List my saved Garrett research chats.”

Calling a tool directly, as the first four examples do, needs Advanced tooling. Listing saved research chats works on a Standard account.

## Access and approvals

Your connection is bound to the workspace you approve. The server checks the paid entitlement on every request, including tool discovery and token refresh. A different workspace needs a separate authorization.

The full catalog includes tools that contact external targets, write workspace data, and run remote tasks. Use only authorized targets and review tool calls in your AI client. Some tools require your workspace's configured broker, provider, or integration; listing a tool does not claim its optional service is already configured. Existing client and server approval requirements still apply.

Queued work is pending; read its completed receipt before relying on a result. Cancellation does not undo effects that already happened.

To revoke a connection, open [Connections](https://agent.garrettstimpson.ca/connections) and disconnect that approval. Removing the package from your AI client alone may not revoke an existing grant. Access tokens last one hour; refresh authorization expires after thirty days. Expired or revoked access requires reconnection.

## Privacy policy

The [plugin privacy policy](https://agent.garrettstimpson.ca/plugins/privacy) covers account identity and billing entitlements, OAuth records, submitted tool arguments, tool results, operational receipts, workspace storage, third-party processing, retention, and data-access requests. The plugin does not request complete conversation history. Content explicitly submitted to a tool or a saved Garrett research chat is processed by that feature.

Tool inputs can be sent to the target or upstream service needed by the tool. Do not submit credentials or unrelated personal data. This package contains public connection metadata and branding, with no account data, owner tokens, private reports, or developer-only service URLs.

## Support

Read the [setup and troubleshooting guide](https://agent.garrettstimpson.ca/plugins) or [support information](https://agent.garrettstimpson.ca/plugins/support). Report public bugs in this repository's issue tracker using a redacted error and tool name. Do not post private evidence, account identifiers, personal data, or tokens in public issues.

The hosted service is governed by the [plugin terms](https://agent.garrettstimpson.ca/plugins/terms). The package code is MIT licensed. Agent Garrett branding remains the property of its owner. This is an Agent Garrett integration; OpenAI and Anthropic do not endorse or operate the service.

Directory submissions and approval are separate from the availability of this source package. Do not interpret a downloadable ZIP or repository release as proof of directory approval.
