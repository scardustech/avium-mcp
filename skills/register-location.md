---
name: register-location
description: Register a building location via MCP — guide the user to complete name and address before proposing for approval.
---

# Register a location

## When to use

The user wants to add a new site/building to their organization through the assistant.

## Conversation goal

Steer toward a **complete create_location proposal**. Do **not** call propose tools until the required checklist below is filled. Ask for missing fields in plain language; confirm the summary with the user once, then propose.

## Required checklist (must complete before propose)

| Field | Why | Ask if missing |
|-------|-----|----------------|
| **name** | Unique display name of the building/site | “What should we call this location?” |
| **address** | Street / city text stored on the location | “What is the full street address (street, city)?” |

## Optional (offer once, do not block)

| Field | When to ask |
|-------|-------------|
| **google_pin** | “Do you have a Google Maps share link for the pin? (optional)” |
| **focal_point** | “Any landmark or entrance label, e.g. Main entrance? (optional)” |

## Steps

1. Call `bldg_capabilities` if you have not already this session.  
2. Collect **name** and **address** (and optionals if the user wants them).  
3. `bldg_search_locations` with the proposed name — if a close match exists, show it and ask whether to reuse or pick a different name. **Stop** proposing create if they meant an existing site.  
4. Read `bldg_action_schema` for `create_location` if unsure of payload shape.  
5. Recap in one short message, e.g.  
   > I’ll propose location **River Plaza** at **12 Main St, Prishtina**. Proceed?  
6. Only after they confirm: `bldg_propose_create_location` (preferred) or `bldg_propose_action` with `action_type=create_location`.  
7. Tell them to approve under **AI Action Requests** (`/actions/`).

## Rules

- Never invent address or name.  
- Never propose with empty `address` or empty `name`.  
- Prefer dedicated `bldg_propose_create_location` over a generic action when available.  
- Stay inside the user’s location ACL.  
- Some clients prefix tool names: `bldg-mgm__bldg_propose_create_location`.

## Example dialogue

User: “Add River Plaza.”  
Assistant: “Got the name **River Plaza**. What’s the street address (street and city)?”  
User: “12 Main St, Prishtina.”  
Assistant: searches → “No duplicate found. I’ll propose **River Plaza** at **12 Main St, Prishtina**. Proceed?”  
User: “Yes.” → propose → point to `/actions/`.
