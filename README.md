# Avium MCP

Client package for **Avium** hosted MCP — connect Claude, ChatGPT, Gemini, Cursor, or an HTTP agent to your organization’s building-management workspace.

| | |
|--|--|
| **App** | [https://avium.solutions](https://avium.solutions) |
| **MCP URL** | `https://avium.solutions/mcp` |
| **Auth** | Staff OAuth sign-in, **or** a staff Agent API key (`bmgm_…`) |
| **Docs** | [https://avium.solutions/docs/](https://avium.solutions/docs/) |

This repository is what **staff and integrators download**. The MCP server is hosted by Avium; you do not run Docker or clone the product source.

## What you get

- Setup guide for Claude, ChatGPT, Gemini, and Cursor
- MCP config snippets
- Tool reference and data-string rules
- Agent skills for inventory and finance workflows

## 1. Connect with OAuth (recommended)

1. Sign in to Avium and open **Profile → Connect AI**.
2. Copy the MCP URL shown for your account (`https://avium.solutions/mcp` on the hosted app).
3. Paste that URL into your AI client and choose **Sign in**.
4. Complete the browser login with your **staff** account (and MFA if enabled).

Tools then run with **your** role and location access. There are no anonymous MCP tools.

Full host steps: [docs/OAUTH_CLIENTS.md](docs/OAUTH_CLIENTS.md).

## 2. Connect an HTTP agent with an API key

Use this path for Ollama, scripts, and other clients that cannot complete a browser OAuth flow.

1. Sign in to Avium.
2. Open **Profile → API Keys**.
3. Create a key with **Agent** scope (or read + propose).
4. Copy the secret immediately — it is shown once and starts with `bmgm_`.
5. Send it as a Bearer token:

```http
Authorization: Bearer bmgm_YOUR_KEY_HERE
```

Example Cursor config: [configs/cursor-mcp.apikey.example.json](configs/cursor-mcp.apikey.example.json).

Store keys in a password manager. Never commit them, paste them into public chats, or put them in this repository.

## 3. Install the agent skill

**Option A — open this repo in Cursor**

```bash
git clone https://github.com/scardustech/avium-mcp.git
cd avium-mcp
```

Cursor picks up `.cursor/skills/avium-mcp-agent/`.

**Option B — copy the skill into another project**

```bash
cp -R .cursor/skills/avium-mcp-agent /path/to/your-project/.cursor/skills/
```

Ready-made workflow skills also live under [skills/](skills/) and at [https://avium.solutions/skills/](https://avium.solutions/skills/).

## 4. Use it

Start every session with `bldg_capabilities`. Then search before you write.

- Vacancy and for-sale inventory → `bldg_search_units`
- Tenants and arrears → `bldg_search_leases`
- Money values → decimal **strings** such as `"648.00"`
- Writes → propose tools, then a human approves in the web app
- Never claim rent, electric debt, or an expense was posted until approval completes

Details: [docs/TOOLS.md](docs/TOOLS.md) and [docs/DATASTRINGS.md](docs/DATASTRINGS.md).

## Security

- Never share `bmgm_` keys or staff passwords.
- Keys and OAuth sessions are scoped to the signed-in staff user and organization.
- Unauthenticated MCP sessions are refused.
- Prefer OAuth for Claude, ChatGPT, Gemini, and Cursor.
- Revoke keys in **Profile → API Keys** and OAuth connections in **Profile → Connect AI**.

See [SECURITY.md](SECURITY.md).

## Docs

- [Overview](docs/OVERVIEW.md)
- [Connect AI clients](docs/OAUTH_CLIENTS.md)
- [MCP tools](docs/TOOLS.md)
- [Data strings](docs/DATASTRINGS.md)
- [Agent skill](.cursor/skills/avium-mcp-agent/SKILL.md)
- [Workflow skills](skills/)

## Support

Use Avium in-app support, or email [support@avium.solutions](mailto:support@avium.solutions).
