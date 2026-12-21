# Connect AI clients (MCP)

**MCP URL:** `https://avium.solutions/mcp`

After you sign in, **Profile → Connect AI** shows the same URL for your account. Use it in every client below.

## Claude (Anthropic) — custom connector

### Step 1 — Server URL

1. Settings → Connectors → **Add custom connector**
2. **Name:** Avium (or your organization name)
3. **URL:** `https://avium.solutions/mcp`
4. Continue when the server check succeeds

### Step 2 — Authentication

| Setting | Choose | Why |
|---------|--------|-----|
| **Authentication** | **Sign in now** | Every MCP tool requires a signed-in staff account. There are no anonymous tools. |
| **OAuth client** | **Register automatically** | Avium registers a public PKCE client when you connect. |
| **Request headers** | *(leave empty)* | OAuth is enough. Do not add API keys here. |

**Do not pick:**

- **Sign in when needed** — tools are never available without an account
- **No sign-in** — open access is disabled; API keys are for HTTP agents, not this Claude OAuth flow
- **Use Claude’s published identity** — not supported; use automatic registration instead
- **Use your own OAuth client** — only if an admin registered a client for you

### After connecting

1. Complete the browser login with your **Avium** username and password (and MFA if enabled).
2. Claude receives an OAuth token for MCP.
3. Tools run with **your** role and location access.

**Claude Code:**

```bash
claude mcp add --transport http avium https://avium.solutions/mcp
```

Then run `/mcp` and authenticate.

## ChatGPT (OpenAI)

1. Enable developer mode / custom connectors
2. Add MCP URL: `https://avium.solutions/mcp`
3. Complete OAuth in the browser

## Gemini (Google)

1. Connected apps / MCP console → add `https://avium.solutions/mcp`
2. Allow the Google redirect
3. Sign in to Avium

## Cursor

1. Add an HTTP MCP server with URL `https://avium.solutions/mcp` (OAuth)
2. Some builds need a bridge:

```bash
npx mcp-remote https://avium.solutions/mcp
```

OAuth example: [configs/cursor-mcp.oauth.example.json](../configs/cursor-mcp.oauth.example.json)

## HTTP agents / Ollama (API key)

1. **Profile → API Keys** → create a key with Agent (or read + propose) scope
2. Send the key as a Bearer token to `https://avium.solutions/mcp`

```http
Authorization: Bearer bmgm_YOUR_KEY_HERE
```

API key example: [configs/cursor-mcp.apikey.example.json](../configs/cursor-mcp.apikey.example.json)

## Skills

Download workflow skills from [https://avium.solutions/skills/](https://avium.solutions/skills/) or copy them from [skills/](../skills/) in this repository.

Public skill catalogs (no login required):

```http
GET https://avium.solutions/skills.json
GET https://avium.solutions/mcp/skills
```

Authenticated MCP sessions can also call `bldg_list_skills` and `bldg_get_skill`.
