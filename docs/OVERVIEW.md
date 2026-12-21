# MCP overview

Avium exposes a hosted **FastMCP** server so AI clients can search portfolio data and propose changes with the same role and location limits as the web app.

## What you can do

- Search locations, units, leases, clients, and sales
- Read lease ledgers, arrears, and meter standings
- Download lease PDFs through short-lived authenticated links
- Propose actions (inventory changes, comments, settlements, expenses) for human approval in the web app

## Authentication

| Client type | How to connect |
|-------------|----------------|
| Claude, ChatGPT, Gemini, Cursor | OAuth — paste `https://avium.solutions/mcp`, then sign in with your staff account |
| Ollama, scripts, other HTTP agents | Staff **Agent API key** as `Authorization: Bearer bmgm_…` |

**MCP URL:** `https://avium.solutions/mcp`

After you sign in, open **Profile → Connect AI** for the same URL and platform steps.

## Safety

- Read tools return only locations you can access
- Writes go through propose tools and wait for approval in the web app
- Use decimal **strings** for money and area (see [DATASTRINGS.md](DATASTRINGS.md))
- Start each session with `bldg_capabilities`
