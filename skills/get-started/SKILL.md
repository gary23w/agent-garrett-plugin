---
name: get-started
description: Set up Agent Garrett in Claude. Checks the account, paid subscription, workspace and connection, and walks the person through whatever is missing. Use when someone has just added the plugin, asks how to sign up, subscribe or connect, asks what Agent Garrett requires, or when an Agent Garrett tool fails with a sign-in, payment-required or workspace message.
---

# Get started with Agent Garrett

Agent Garrett is a hosted, paid service. This plugin is only the connection to it. Adding the plugin does not create an account, start a subscription or grant access to any tool.

Say that plainly first. Then find out which step the person is on and take them through the steps they still need, one at a time. Wait for them to finish a step before giving the next one.

## What is required

1. An Agent Garrett account.
2. An active paid Agent, Security, or Max subscription. A trial, a Chat-only subscription or free access does not open this plugin.
3. A ready workspace on that account.
4. A connection the person approves by signing in from Claude.
5. For direct tool calls, Advanced tooling approval. It is separate from the plan and is covered by the `advanced-tooling` skill. Without it, the connection still reaches Garrett research chat.

## Find out where they are

Call the `garrett_profile` tool on the `agent-garrett` server.

- It returns a workspace id and the account email: the account, subscription, workspace and connection are all in place. Go to "Confirm the connection".
- The tool is missing, or the server asks for authentication: the person has not connected. Ask whether they already have an Agent Garrett account with a paid plan, and start at the first step they have not done.
- It fails with one of the messages under "What a refusal means": go to the step named there.

## The steps

### 1. Create the account

Open [agent.garrettstimpson.ca/login](https://agent.garrettstimpson.ca/login) and sign in or create an account.

### 2. Subscribe to a paid plan

Open [agent.garrettstimpson.ca/dashboard#choose-plan](https://agent.garrettstimpson.ca/dashboard#choose-plan) and choose Agent, Security, or Max. The price and renewal terms are shown there and at checkout. Do not quote a price yourself. Payment happens on Agent Garrett's checkout page. This plugin cannot buy, change or cancel a subscription.

### 3. Have a ready workspace

Open [agent.garrettstimpson.ca/connections](https://agent.garrettstimpson.ca/connections). If no workspace is listed, choose **Create workspace** and wait until it is ready.

### 4. Connect from Claude

- In Claude Code, run `/mcp`, choose `agent-garrett`, and start authentication. A browser opens at Agent Garrett.
- In other Claude apps, choose **Connect** when the app offers to connect Agent Garrett.

On the Agent Garrett page the person signs in, picks the workspace, reads the approval text and chooses **Allow access**. The approval grants the toolset in that one workspace. A different workspace needs its own approval.

### 5. Confirm the connection

Call `garrett_profile` again. A workspace id and email mean the connection works. Tell the person what they can use now:

- Garrett research chat, their saved research chats, and reading or cancelling work already accepted for them.
- Direct tool calls only if their account has Advanced tooling approval. If they want those, use the `advanced-tooling` skill.

## What a refusal means

| Message | Meaning | Go to |
| --- | --- | --- |
| "Connect your paid Agent Garrett account using OAuth." | Not connected | Step 4 |
| "Plugin authorization is invalid, expired, or revoked. Reconnect your account." | The approval ended | Step 4 |
| "A paid Agent plan is required", or "The public plugin requires an active paid Agent, Security, or Max plan." | No active paid plan | Step 2 |
| "Finish creating your Agent workspace in the dashboard before connecting." | No ready workspace | Step 3 |
| "This needs Advanced tooling." | Connected, but the tool needs Advanced approval | `advanced-tooling` skill |

An approval renews itself for thirty days. After that, or after the person disconnects it, they sign in again.

## Rules

- Never ask for a password, card number, token or sign-in code. Sign-in and payment happen only on Agent Garrett's own pages.
- Do not state prices, discounts or how likely an approval is.
- Do not say a step is done until `garrett_profile` or the person confirms it.
- To end a connection, the person opens [agent.garrettstimpson.ca/connections](https://agent.garrettstimpson.ca/connections) and disconnects it. Removing the plugin from Claude may not end an approval that already exists.
- Setup help and support: [agent.garrettstimpson.ca/plugins](https://agent.garrettstimpson.ca/plugins) and [agent.garrettstimpson.ca/plugins/support](https://agent.garrettstimpson.ca/plugins/support).
