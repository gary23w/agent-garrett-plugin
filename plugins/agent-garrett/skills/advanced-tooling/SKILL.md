---
name: advanced-tooling
description: Explain Garrett Standard and Advanced permissions, how to apply, and what to do when Agent Garrett refuses a direct analysis tool.
---

# Garrett permissions

Identify which service returned the error. OpenAI manages Daybreak access. Agent Garrett controls the connected workspace, subscription, allowances and tool permissions. Neither approval supplies authorization to investigate a particular system.

## Choose a permitted workflow

- **Standard** supports `garrett_profile`, saved Garrett research chats, supported evidence reviews and receipts for the account's own work. A review started with `garrett_tater_review_start` saves a new chat and uses hosted model allowance. Explain the cost in plan usage before starting one.
- **Advanced** adds direct analysis tools such as `ioc_extract`, `cvss` and `forensic_timeline`. Access depends on a separate application and signed agreement. A paid plan alone does not grant it.
- When the server says **This needs Advanced tooling**, explain which operation was refused. Offer a supported Standard review if it fits the request and the user approves saving the evidence. Never route a refused operation through another tool, account or chat.
- For missing authentication or plan errors use `agent-garrett:get-started`. If a monthly allowance is exhausted, stop the affected work. Report a renewal time only if the service provides one.

## Application

In **Plan & settings**, a user with a verified email can open **Apply for Advanced tooling**, describe their own intended use and authorization, and save the application. They request the current agreement from Agent Garrett, sign it themselves, upload the signed PDF in the dashboard and submit it for operator review. Keep the agreement and personal details out of chat. The dashboard shows the decision. Never promise approval or suggest changing plans to obtain it.
