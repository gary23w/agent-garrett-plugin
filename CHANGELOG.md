# Changelog

## 1.3.1 · Evidence reviews

- Connect to one workspace through a dedicated OAuth issuer.
- Use the same five evidence review actions across account types.
- Keep the nine skills and the Agent Garrett display picture.
- Add a walkthrough using fictional incident records and route inventories.

## 1.3.0 · Daybreak branch

- Install Agent Garrett in Codex from the `garrett` marketplace on GitHub.
- Sign in to one Garrett workspace and check the connection without displaying account identifiers.
- Review authorized assessment findings, triage incident evidence and prepare a handoff between Red and Blue teams.
- Use nine Codex skills with the existing paid MCP endpoint. OpenAI manages Daybreak access separately.

Earlier entries describe the shared package before this branch split from version 1.2.2.

## 1.2.2

- Every goal skill has a "Stay inside the plan" section: it keeps status checks apart, reuses one research chat, and stops without retrying when a monthly allowance is used.

## 1.2.1

- The skills name Agent Garrett's pages instead of linking to them. The README keeps every link.
- The README on the `claude` branch gives the connector address as a link.

## 1.2.0

- Goal skills: `malware-hunter`, `phishing-hunter`, `malvertising-hunter`, `dark-web-watch`, `red-team` and `blue-team`. Each one is a standing goal that Claude keeps working until it is told to stop.
- Every goal skill directs Claude to do all of its work inside the person's Agent Garrett workspace, and to run, open and save nothing on their computer.

## 1.1.5

- The README on the `claude` branch says in plain words what the tools can do.

## 1.1.4

- The `claude` branch carries its own README, written for Claude's plugin directory.
- Links in the skills are written as named links.

## 1.1.3

- The Claude files are also published on the `claude` branch, which holds only what Claude's plugin directory reads.

## 1.1.2

- Changelog wording only.

## 1.1.1

- The portable MCP configuration lists only the server type and address, as its schema requires. Sign-in is discovered from the server's published OAuth metadata.
- The listing icon is also stored beside the Claude manifest, where Claude's directory reads it.

## 1.1.0

- Claude skills: `get-started` walks through the account, paid subscription, workspace and connection; `advanced-tooling` explains Standard and Advanced tooling and the application; `security-research` guides research and authorized investigations.
- The README lists every requirement and says which calls need Advanced tooling.

## 1.0.0

- Public plugin metadata for ChatGPT, Codex, and Claude.
- Universal HTTPS MCP endpoint with per-user OAuth and workspace selection.
- Full customer toolset with paid Agent, Security, or Max entitlement required.
- No developer credentials, private reports, local executables, or lifecycle hooks in the package.
