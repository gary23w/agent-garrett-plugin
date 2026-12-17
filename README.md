<img align="right" src="plugins/agent-garrett-reviews/assets/icon.png" alt="Agent Garrett" width="108" height="108">

# Agent Garrett 1.3.1 for Codex

Review an authorized assessment, reconstruct an incident from redacted alerts or compare a supplied inventory with an advisory. [Watch the 82-second walkthrough](https://agent.garrettstimpson.ca/agent-garrett-1.3.1-walkthrough.mp4) for a replay of five live examples using synthetic data.

Teams using Daybreak Red or Blue can install this build directly from GitHub. OpenAI manages Daybreak eligibility and the official plugin directory separately.

## Install from GitHub

Use a current Codex CLI and Git.

```sh
codex plugin marketplace add gary23w/agent-garrett-plugin --ref reviews
codex plugin add agent-garrett-reviews@garrett-reviews
codex mcp login agent-garrett-reviews
codex mcp get agent-garrett-reviews
```

For an offline copy of the package, extract the full release ZIP including `.agents`. From that folder, use `codex plugin marketplace add .` in place of the first command. Signing in and running tools require internet access.

On the Garrett page, check the client name and select the intended workspace before choosing **Allow access**. Keep codes and callback URLs private. Start a new Codex session and ask Agent Garrett to check the connection without displaying identifiers.

The hosted service requires an eligible Garrett account and a ready workspace. Users must be at least 18 or the local age of majority if higher under the [service terms](https://agent.garrettstimpson.ca/terms). You can revoke a connection under **Connections**.

## What this connection can do

The `reviews` branch uses the [dedicated MCP server](https://api.garrettstimpson.ca/reviews/mcp). Every connected account sees the same five tools.

| Tool | Use |
| --- | --- |
| `garrett_profile` | Verify the connected workspace. |
| `garrett_chat_list` | List saved chats and check the account allowance. |
| `garrett_chat_get` | Read saved history or retrieve a review by its receipt. |
| `garrett_start_evidence_review` | Save an incident, website, route, artifact or advisory review. |
| `garrett_chat_stop` | Cancel a pending review started by this connection. |

Starting a review uses a saved-chat slot and hosted model allowance. Reviews use the evidence you supply or a saved monitor observation. Use only authorized, redacted material. Treat model conclusions as hypotheses until verified against the source records.

## Try a synthetic case

> Use a new saved Agent Garrett incident review. E1 at 12:00Z shows a denied sign-in. E2 at 12:03Z shows a new device accepted. E3 at 12:08Z shows a session revoked. Build the timeline and identify what evidence is missing before we conclude that the account was compromised.

The nine skills cover setup, permissions, assessment handoffs, incident triage, advisory research, artifact reports, phishing reports, malicious ad reports and breach notices.

[Plugin privacy](https://agent.garrettstimpson.ca/plugins/privacy) · [Plugin terms](https://agent.garrettstimpson.ca/plugins/terms) · [Support](https://agent.garrettstimpson.ca/plugins/support)
