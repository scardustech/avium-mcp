---
name: register-meter
description: Register electric meters for units or leases via MCP, with human approval.
---

# Register a meter

## When to use

Attach an electric (or similar) meter to a unit or lease context.

## Steps

1. Resolve unit (and lease if needed) with search/get tools  
2. Read `bldg_action_schema` for create/update meter fields  
3. `bldg_propose_create_meter` with serial, type, and optional initial reading (STRING)  
4. User approves in `/actions/`  

## DATASTRINGS

- Initial reading / amounts as decimal **strings**  
- Dates as `YYYY-MM-DD`  
- Prefer meter UUID from search results for later settle proposes  

## Note

Electric debt settlement is propose/API only (no separate meter payment UI).
