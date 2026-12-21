---
name: register-parking
description: Register parking places tied to a location or unit via MCP propose + approval.
---

# Register parking

## When to use

Add parking stalls or labels for a location (optionally assigned to a unit).

## Steps

1. Resolve location (and unit if assigning) via search/get tools  
2. `bldg_propose_create_parking` / `bldg_propose_update_parking` (or `bldg_action_schema` + `bldg_propose_action`)  
3. User approves in **AI Action Requests**  

## Tips

- Keep labels short and unique within the location (`P-12`, `B1-04`)  
- Confirm the target location UUID from a prior search — do not guess  
