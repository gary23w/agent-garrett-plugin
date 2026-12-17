---
name: advanced-tooling
description: Explains Agent Garrett's Standard and Advanced tooling and how to apply for Advanced. Use when a tool call is refused with "This needs Advanced tooling", when someone asks what their account can use, why a tool was refused, how to apply for Advanced tooling, or wants people, dark-web or recon research or direct tool access.
---

# Standard and Advanced tooling

Every Agent Garrett account is Standard unless Agent Garrett's operator has approved it for Advanced. Advanced is granted to one account after an application and a signed agreement. A higher plan does not grant it.

## What each level reaches through this connection

**Standard**

- Garrett research chat: `garrett_chat_list`, `garrett_chat_create`, `garrett_chat_send`, `garrett_chat_get`, `garrett_chat_stop` and `garrett_tater_review_start`.
- `garrett_profile`, and reading or cancelling work already accepted for the account: `garrett_work_get` and `garrett_work_cancel`.
- Inside a research chat, the Standard security tools: vulnerability intelligence, OSINT lookups, forensics, malware and encoding utilities, and the `email_security`, `jwt`, `cidr` and `timestamp` utilities.

**Advanced**

- Every other tool called directly from Claude.
- People research and dark-web research, and the `origin_ip`, `subdomains`, `typosquat` and `dork` tools.
- Tasks the person creates, runs or steers themselves.

A Standard account that calls an Advanced tool gets this refusal, and nothing runs:

> This needs Advanced tooling. Submit an application and signed agreement in Plan & settings for operator review. Standard chat and all automated protection keep working.

## When a call is refused

1. Tell the person once, in one sentence, that the tool needs Advanced tooling and their account is Standard. Nothing ran.
2. If the work has a Standard route, carry on through a research chat: create or reuse a chat whose `tool_names` include the Standard tool, send the request, and read the result. Say that you are doing this, that it uses the account's hosted model allowance, and that it takes longer than a direct call.
3. If the work needs people research, dark-web research, or the `origin_ip`, `subdomains`, `typosquat` or `dork` tools, stop. Say that it has no Standard route, and offer the application steps below.
4. Mention applying for Advanced tooling once in a conversation. Do not raise it again unless the person asks.

## How to apply

The application is made by the person, in their own dashboard. Give them these steps:

1. Open [agent.garrettstimpson.ca/dashboard#advanced-tooling-panel](https://agent.garrettstimpson.ca/dashboard#advanced-tooling-panel) (Plan & settings, "Apply for Advanced tooling"). The account email must be verified.
2. Fill in the form: full name; organization or client, if any; what Advanced tooling is needed for; and who authorized the targets to be investigated. Tick the acknowledgement and choose **Save application**.
3. Email <info@garrettstimpson.ca> for the current agreement, sign it, and upload the signed PDF (up to 5 MB) on the same panel. Choose **Submit signed PDF for review**.
4. Wait for operator review. The panel shows the status: saved and waiting for the signed agreement, waiting for review, approved, or declined.

Uploading the PDF does not grant access. Once approved, the existing connection gains Advanced tooling without reconnecting. If approval is later revoked, the connection returns to Standard.

Who Advanced tooling is for and how approval works: [garrettstimpson.ca/posts/2026/12/12/who-agent-garrett-advanced-tooling-is-for/](https://garrettstimpson.ca/posts/2026/12/12/who-agent-garrett-advanced-tooling-is-for/).

## Rules

- Do not promise or predict approval. The operator decides.
- Do not suggest a plan change as a way to get Advanced tooling.
- Do not state a price for Advanced tooling.
- Do not write the purpose or authorization answers for the person. They describe their own work and their own authorization, in their own words.
- Do not look for another way to reach people research, dark-web research or the `origin_ip`, `subdomains`, `typosquat` and `dork` tools on a Standard account. That refusal is the account's scope, not an error to work around.
