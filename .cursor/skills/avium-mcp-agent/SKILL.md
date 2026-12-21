---
name: avium-mcp-agent
description: Use Avium MCP tools to search portfolio data and propose inventory or finance changes. Gather required fields, wait for confirmation, and never claim money moved until a human approves.
---

# Avium MCP agent

## When to use

The user wants help with an Avium organization: locations, units, leases, arrears, expenses, or meter debt.

## Session start

1. Call `bldg_capabilities`.
2. Stay inside the returned location access.
3. Use search tools before get/propose tools.

## Routing

| User intent | Tool |
|-------------|------|
| Vacant units or for-sale inventory | `bldg_search_units` |
| Tenants, leases, arrears | `bldg_search_leases` / `bldg_find_lease` |
| One lease ledger | `bldg_get_lease` |
| Organization expenses | `bldg_list_expenses` / `bldg_get_expense` |

Never answer a vacancy or for-sale question from the lease list.

## Datastrings

- Money and area: decimal **strings** (`"648.00"`, `"85.50"`)
- Dates: `YYYY-MM-DD`
- Lease ids: `LS-…` when available

## Writes

1. Collect every required field.
2. Confirm a one-line summary with the user.
3. Call the dedicated `bldg_propose_*` tool.
4. Return the action id and tell the user to approve it in the web app.
5. Never say a payment, settlement, or expense was posted until approval completes.

## Skills in this repo

- [inventory onboarding](../../../skills/inventory-onboarding.md)
- [register location](../../../skills/register-location.md)
- [register unit](../../../skills/register-unit.md)
- [register parking](../../../skills/register-parking.md)
- [register meter](../../../skills/register-meter.md)
- [finance](../../../skills/finance-mcp.md)

## Do not

- Ask the user to paste a password into chat
- Repeat or store a full `bmgm_` API key
- Invent missing addresses, areas, or amounts
- Bypass approval for money movements
