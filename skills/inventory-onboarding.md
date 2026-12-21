---
name: inventory-onboarding
description: Onboard a site via MCP — complete location then units (and parking/meters only if the plan allows), steering each step to full required fields before approval.
---

# Inventory onboarding

Use when a tenant wants to register a new site end-to-end through an AI assistant.

## Conversation goal

Drive a **complete inventory registration**: finish the location, then each unit, with every required field collected **before** any propose. Prefer a short checklist of what’s left rather than proposing incomplete rows.

## Order of operations

1. `bldg_capabilities`  
2. `bldg_search_locations` — avoid duplicate sites  
3. Follow **register-location** until name + address are confirmed and proposed  
4. Follow **register-unit** for each unit (name + sqm + unit_type)  
5. **Parking** — only if the org plan allows parking; otherwise skip and say parking is not on this plan  
6. **Meters** — only if the org plan allows meters; otherwise skip  
7. Remind the user to approve pending rows under **AI Action Requests** (`/actions/`)

## Steering pattern (each entity)

1. Ask for missing required fields (one clear ask, or a short bullet list of what’s still needed).  
2. Confirm a one-line summary with the user.  
3. Propose only after “yes” / explicit proceed.  
4. Move to the next entity.

Do not jump ahead to parking/meters while the location or units are still incomplete.

## Rules

- Money and area values are decimal **strings** in payloads (e.g. sqm `"85.50"`).  
- Prefer dedicated tools: `bldg_propose_create_location`, `bldg_propose_create_unit`, `bldg_propose_create_parking`, `bldg_propose_create_meter` — never silent writes.  
- Respect free-tier limits (e.g. 1 location, 5 units; parking/meters only on enterprise). If a propose fails on capacity or feature flags, explain plainly.  
- Stay inside the user’s location ACL.  
- Some clients prefix tool names: `bldg-mgm__bldg_capabilities`, etc.
