# Agent Garrett

The official Agent Garrett plugin for Claude. Connect the full customer MCP toolset to your own Garrett workspace: threat intelligence, indicators, forensic analysis, authorized investigations, saved research, and runtime tools.

**An Agent Garrett account, an active paid Agent, Security, or Max plan, and a ready workspace are required.** A Chat-only plan, trial, or developer access does not grant access to this public plugin. Adding the plugin does not activate or purchase a subscription.

## What you need

Agent Garrett is a hosted, paid service, and this plugin is the connection to it. Before any tool works you need all of these:

1. **An Agent Garrett account.** Sign in or create one at [agent.garrettstimpson.ca/login](https://agent.garrettstimpson.ca/login).
2. **A paid subscription.** Choose Agent, Security, or Max under [Choose a plan](https://agent.garrettstimpson.ca/dashboard#choose-plan). The price and renewal terms are shown there and at checkout.
3. **A ready workspace.** Create one under [Connections](https://agent.garrettstimpson.ca/connections) if none is listed.
4. **Your approval of the connection.** You sign in from Claude and allow access to one workspace.

Direct tool calls need one more thing: **Advanced tooling approval**. Every account is Standard until Agent Garrett's operator approves an application and a signed agreement, and a higher plan does not grant it. A Standard account reaches Garrett research chat, its saved research chats, and its own work receipts through this plugin. Apply [in your dashboard](https://agent.garrettstimpson.ca/dashboard#advanced-tooling-panel), read [who Advanced tooling is for](https://garrettstimpson.ca/posts/2026/12/12/who-agent-garrett-advanced-tooling-is-for/), and ask for the current agreement at [info@garrettstimpson.ca](mailto:info@garrettstimpson.ca).

In Claude, ask "help me get started with Agent Garrett". Claude checks which of these steps you have done and walks you through the rest.

## Connect

When the directory listing is available, add Agent Garrett in Claude and choose **Connect**. Sign in at Agent Garrett, choose your workspace, and approve the connection.

In Claude Code, open the MCP server list, choose `agent-garrett`, and start authentication. Your browser opens the same Agent Garrett sign-in and approval page.

For a custom remote MCP connector, use this address: [https://api.garrettstimpson.ca/plugins/mcp](https://api.garrettstimpson.ca/plugins/mcp)

Choose Streamable HTTP and OAuth. Dynamic Client Registration and authorization code with PKCE are supported. You supply your own account authorization during connection; no shared sign-in or developer account is bundled in this plugin.

Nothing in this plugin runs on your computer, and it needs no other plugin.

## Skills

- **get-started** checks your account, subscription, workspace and connection, and walks you through any step that is missing.
- **advanced-tooling** explains Standard and Advanced tooling and how to apply.
- **security-research** guides vulnerability lookups, indicator triage, forensic analysis and authorized investigations.

Goal skills are standing goals. Claude keeps working one until you tell it to stop or no authorized path is left:

- **malware-hunter** dissects malware and phishing kits, reconstructs delivery and exfiltration chains, and connects campaign infrastructure.
- **phishing-hunter** finds and investigates active phishing campaigns, and prepares reports for you to send.
- **malvertising-hunter** captures marked search ads without clicking them, and follows the chain from ad to landing page to payload.
- **dark-web-watch** monitors onion sources, ransomware claims and breach claims, and verifies a claim before repeating it.
- **red-team** works an authorized engagement from the attacker's side, inside the scope and rules you state.
- **blue-team** works alerts, incidents and exploited vulnerabilities for the systems you defend.

Every goal skill directs Claude to do all of its work inside your Agent Garrett workspace, through this connection. Commands run only inside the workspace's container, and samples and evidence stay in its private vault. Claude is told to run, open and save nothing on your computer for these goals.

Most goal steps need Advanced tooling. Much of **blue-team** also runs on a Standard account.

Claude loads these on its own when a request matches.

## Examples

- “Extract the indicators from this text: suspicious.example and 192.0.2.10. Do not contact them.”
- “Decode this base64 text: SGVsbG8sIEdhcnJldHQh.”
- “Calculate the CVSS v3.1 base score for CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H.”
- “Calculate the network and broadcast addresses for 192.0.2.17/24 without scanning it.”
- “List my saved Garrett research chats.”

Calling a tool directly, as the first four examples do, needs Advanced tooling. Listing saved research chats works on a Standard account.

## What the tools can do

The tools run on Agent Garrett's servers, inside the workspace you approved. Many only read. Others act, and this is what they can do, in plain words.

On a Standard account, Claude reaches only these:

- **Read.** List your saved research chats, read their answers, read the receipt for work you started, and read which Garrett account the connection belongs to.
- **Create and send.** Create a saved research chat in your workspace, start an evidence review in a new saved chat, and send a research prompt to a chat. Each of these counts against your plan's saved-chat and hosted model allowances. A research chat uses Garrett's tools itself while it answers, within what your account allows.
- **Cancel.** Stop research that is queued or running, and cancel queued work.

With Advanced tooling, Claude can also call the rest of the catalog directly:

- **Send requests to outside hosts.** Tools fetch pages and headers, crawl a site, check storage bucket names, and run an active network scan through your workspace's broker, against the target you name. Lookup tools query public sources about a domain, address, certificate, vulnerability, email address or username.
- **Run programs.** Tools run programs inside your workspace, including a terminal session that stays open.
- **Write and change.** Tools write, edit and overwrite files in your workspace. They record assets, facts, findings and reports, set a task's scope, goals and limits, and add or change the workspace's own tools, skills and connected servers.
- **Delete.** One tool deletes a host's asset records from the asset library your workspace's tasks share, and that cannot be undone. Overwriting a file replaces what was there.
- **Start and stop work.** Tools start tasks, steer them, pause them and stop them. They queue file analysis in an isolated runner and cancel it.
- **Post and publish.** One tool posts a note to your own private Hive board. It can also prepare a draft for the shared Hive. A draft is published only when you publish it from your dashboard.
- **Draft.** One tool drafts a disclosure email to a domain's security contact. It does not send the email.

**Pay and change access.** The catalog Agent Garrett provides has no tool that makes a payment, changes your plan, or changes who can sign in to your account.

## Access and approvals

Your connection is bound to the workspace you approve. The server checks the paid entitlement on every request. A different workspace needs a separate authorization.

The full catalog includes tools that contact external targets, write workspace data, and start remote tasks. Use only authorized targets and review tool calls in Claude. Some tools require your workspace's configured broker, provider, or integration; listing a tool does not claim its optional service is already configured. Existing client and server approval requirements still apply.

Queued work is pending; read its completed receipt before relying on a result. Cancellation does not undo effects that already happened.

To revoke a connection, open [Connections](https://agent.garrettstimpson.ca/connections) and disconnect that approval. Removing the plugin from Claude alone may not revoke an existing grant. An approval renews itself for thirty days. After that, or after you disconnect it, you sign in again.

## Privacy policy

The [plugin privacy policy](https://agent.garrettstimpson.ca/plugins/privacy) covers account identity and billing entitlements, OAuth records, submitted tool arguments, tool results, operational receipts, workspace storage, third-party processing, retention, and data-access requests. The plugin does not request complete conversation history. Content explicitly submitted to a tool or a saved Garrett research chat is processed by that feature.

Tool inputs can be sent to the target or upstream service needed by the tool. Do not submit sign-in details or unrelated personal data. This package contains public connection metadata and branding, with no account data, private reports, or developer-only service URLs.

## Support

Read the [setup and troubleshooting guide](https://agent.garrettstimpson.ca/plugins) or [support information](https://agent.garrettstimpson.ca/plugins/support). Report public bugs in this repository's issue tracker using a redacted error and tool name. Do not post private evidence, account identifiers, sign-in details, or personal data in public issues.

The hosted service is governed by the [plugin terms](https://agent.garrettstimpson.ca/plugins/terms). The package code is MIT licensed. Agent Garrett branding remains the property of its owner. This is an Agent Garrett integration; Anthropic does not endorse or operate the service.

Directory submission and approval are separate from the availability of this source package. A repository release is not proof of directory approval.
