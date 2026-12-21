# Security

This public repository contains **client documentation only**. It does not include the Avium application, MCP server source, deployment secrets, or customer data.

## Credentials

- Do not commit API keys, OAuth tokens, passwords, or `.env` files.
- Example configs use placeholders such as `bmgm_YOUR_KEY_HERE`.
- If a real key is ever pasted into a fork, issue, or chat, revoke it in **Profile → API Keys** and create a new one.

## Access model

- MCP tools require a signed-in staff OAuth session or a valid staff Agent API key.
- Access follows that user’s role and location permissions.
- Money movements stay in a human approval queue. Agents must not treat a pending proposal as a completed payment.

## What this repo does not document

Operator-only deployment flags, internal service tokens, and server bypass settings are omitted on purpose. Hosted Avium MCP always requires authentication.

## Report a problem

Email [support@avium.solutions](mailto:support@avium.solutions). Do not open a public issue that contains keys, tokens, or tenant data.
