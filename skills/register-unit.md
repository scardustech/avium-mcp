---
name: register-unit
description: Register units under a location via MCP — collect name, area (m²), and type before proposing for approval.
---

# Register a unit

## When to use

Add one or more rentable/saleable units to an **existing** location through the assistant.

## Conversation goal

Steer toward a **complete create_unit proposal** for each unit. Do **not** call propose tools until the required checklist is complete. If the user gives a partial request (“add A-201”), ask for what’s missing before proposing.

## Required checklist (must complete before propose)

| Field | Why | Ask if missing |
|-------|-----|----------------|
| **location** | Parent building (UUID from search/get) | “Which location? Name or pick from search.” Resolve with `bldg_search_locations` / `bldg_get_location`. |
| **name** | Unit label (prefer unique within the site) | “What is the unit name or number (e.g. A-201)?” |
| **sqm** | Area in m² — stored as a **decimal string** | “What is the floor area in square meters?” Send as `"92.50"`, never a raw float in JSON. |
| **unit_type** | Classification for reports | “What type? apartment, house, villa, office, cafe_restaurant, space, or undefined.” Prefer a real type over `undefined` when the user knows it. |

## Optional (only if user is selling / assigning now)

- Sale status / price / buyer fields — only when they explicitly want a for-sale unit; otherwise leave unset (defaults to not for sale).  
- Lease assignment — usually later; do not block registration on it.

## Steps

1. Resolve the **location** (search → get). If unknown, ask.  
2. Collect **name**, **sqm**, and **unit_type**.  
3. If they already named a unit, list units on that location (via get/search tools) and warn on duplicate names.  
4. Recap:  
   > Under **River Plaza**, propose unit **A-201**, **92.50 m²**, type **apartment**. Proceed?  
5. After confirm: `bldg_propose_create_unit` (preferred) or `bldg_propose_action` with `create_unit`.  
6. For a batch (“floors 2–3”), walk unit-by-unit or confirm a clear list; each propose still needs name + sqm (+ type).  
7. Point the user to **AI Action Requests** (`/actions/`) to approve.

## Rules

- **Never** propose without `sqm` — the API requires it.  
- Always send `sqm` as a decimal **string** (e.g. `"85.50"`).  
- Do not guess floor area; ask.  
- Stay inside the user’s location ACL and free-tier **unit limit** (if propose fails on capacity, explain and stop).  
- Prefixed tool name: `bldg-mgm__bldg_propose_create_unit`.

## Example dialogue

User: “Under River Plaza add A-201.”  
Assistant: “Location **River Plaza** found. Area in m² for **A-201**? And unit type (apartment, office, …)?”  
User: “92.5, apartment.”  
Assistant: “Propose **A-201**, **92.50 m²**, **apartment** at River Plaza. Proceed?” → propose.
