<img align="right" src="plugins/agent-garrett/assets/icon.png" alt="" width="108" height="108">

# Agent Garrett for Codex

Turn a completed security assessment into a list of fixes, build an incident timeline from redacted logs, or compare a software inventory with a vendor advisory. Agent Garrett connects Codex to one Garrett workspace over MCP.

This GitHub release is for teams using **Daybreak Red** or **Daybreak Blue**. Both use the same plugin. OpenAI manages Daybreak access and model availability. Agent Garrett manages workspace access and tool permissions.

## Install from GitHub

Use a current [Codex CLI](https://developers.openai.com/codex/cli/) and Git. Run these commands in a terminal.

```sh
codex plugin marketplace add gary23w/agent-garrett-plugin --ref daybreak
codex plugin add agent-garrett@garrett
codex mcp login agent-garrett
```

Sign in on the Agent Garrett page, select your workspace and choose **Allow access**. Review the client name and callback destination first. Keep the callback URL, sign-in codes and tokens out of chat.

Start a new Codex session. For an approved Daybreak account, check `/daybreak` in the CLI or the Advanced model picker on desktop. Use the account or workspace that has the approval. See [Using Daybreak in Codex](https://help.openai.com/en/articles/20001607-using-daybreak-in-codex-cli).

Try a read-only connection check in a new conversation.

> Use Agent Garrett to check my connection with garrett_profile. Tell me whether it works without showing my email or workspace ID.

If the server is missing, run `codex plugin list --marketplace garrett` and `codex mcp list`. The plugin should be enabled and the server should be named `agent-garrett`. If your organization restricts plugins or external MCP connections, contact your administrator.

## What you need

| Access | How it works |
| --- | --- |
| Daybreak Red or Blue | [OpenAI Trusted Access](https://help.openai.com/en/articles/20001258-openai-daybreak-trusted-access) controls the available models and settings. Installing this public package neither grants nor verifies a tier. |
| Agent Garrett | [Sign in](https://agent.garrettstimpson.ca/login) with an active paid [Agent, Security or Max plan](https://agent.garrettstimpson.ca/dashboard#choose-plan) and a [ready workspace](https://agent.garrettstimpson.ca/connections). Trials and Chat-only plans do not qualify. |
| Standard tooling | Check your connection, read your saved research and request supported evidence reviews. Saved reviews use a chat slot and hosted model allowance. MCP requests count toward your plan, including status checks. |
| Advanced tooling | Direct analysis tools require [separate approval](https://agent.garrettstimpson.ca/dashboard#advanced-tooling-panel) from Agent Garrett after an application and signed agreement. Daybreak access and plan upgrades do not confer this approval. |

## Try a review

In Codex CLI, type `$` or open `/skills` to choose a skill. Look for the `agent-garrett:` prefix.

**Red team handoff** · Use `$agent-garrett:red-team` to check an existing authorized assessment against its evidence, identify controls that held and define what would verify each fix.

> Use Agent Garrett to prepare a handoff for Blue from these fictional findings. The inventory lists GET /health. A saved report also shows GET /status. A ticket says the documentation was updated, but there is no updated inventory. What can we verify from this evidence alone?

**Blue team triage** · Use `$agent-garrett:blue-team` to correlate alerts, rank remediation work and identify the next record a responder needs.

> Review these synthetic events in this chat only. At 12:00 UTC a sign-in was denied. At 12:03 UTC a new device signed in. At 12:08 UTC the session was revoked. Build the timeline and explain what we would need to confirm account misuse.

These reviews can use supplied text without creating a saved chat. To try a hosted review, ask Agent Garrett to save and review the synthetic events in your workspace. A queued receipt means the result is still pending.

### Other skills

| Skill | Use it for |
| --- | --- |
| `get-started` | Connect a workspace or resolve a sign-in issue. |
| `advanced-tooling` | Check which operations need approval and how to apply. |
| `security-research` | Read saved research, check advisories or review an evidence packet. |
| `malware-hunter` | Interpret static findings and quarantine records. |
| `phishing-hunter` | Assess redacted message headers and mail gateway evidence. |
| `malvertising-hunter` | Reconstruct an ad incident from existing logs. |
| `dark-web-watch` | Check a reported breach claim against internal evidence. |

## Data and permissions

Use only evidence and systems you own or have explicit permission to analyze. The skills focus on supplied evidence and workspace records. They do not initiate live target testing. The connected server can expose additional tools according to your account. Some can contact third parties, create tasks or change workspace data. Review each tool request and redact secrets and unnecessary personal information before sharing evidence.

The [plugin configuration](plugins/agent-garrett/mcp.json) uses Streamable HTTP at `https://api.garrettstimpson.ca/plugins/mcp` with per-user OAuth. The client discovers registration and sign-in endpoints from the server. The plugin contains no credentials, local executables or lifecycle hooks.

To remove the plugin locally, run `codex plugin remove agent-garrett@garrett`. To end the grant, disconnect it on the [Connections page](https://agent.garrettstimpson.ca/connections).

## Versions and support

- **Update** the GitHub source with `codex plugin marketplace upgrade garrett`.
- **Pin a version** on a new installation by replacing `--ref daybreak` in the first command with `--ref daybreak-v1.3.0`.
- **Install from an archive** by extracting the [release ZIP](https://github.com/gary23w/agent-garrett-plugin/releases/tag/daybreak-v1.3.0). In the directory containing `.agents` and `plugins`, use `codex plugin marketplace add .` as the first command. Sign-in and hosted tools require an internet connection.

For help, see [support](https://agent.garrettstimpson.ca/plugins/support), [privacy](https://agent.garrettstimpson.ca/plugins/privacy) and [terms](https://agent.garrettstimpson.ca/plugins/terms). Keep private evidence and account information out of public issues. The [MIT license](LICENSE) covers the package code. Garrett Stimpson retains the branding rights.

Garrett Stimpson publishes this marketplace independently on GitHub. OpenAI does not operate or endorse Agent Garrett. A GitHub release does not imply approval in OpenAI’s plugin directory. See [main](https://github.com/gary23w/agent-garrett-plugin/tree/main) for the shared package and [claude](https://github.com/gary23w/agent-garrett-plugin/tree/claude) for the Claude distribution.
