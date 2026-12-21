# MCP tools reference

Start every session with `bldg_capabilities`.

## Discovery and analytics

- `bldg_capabilities` — scopes, locations, endpoint map, balance concepts
- `bldg_portfolio_analytics` — occupancy, arrears, aging, top debtors
- `bldg_action_schema` — valid propose action types and payloads
- `bldg_list_skills` / `bldg_get_skill` — workflow skills

## Locations and units

- `bldg_search_locations` / `bldg_get_location`
- `bldg_search_units` / `bldg_get_unit` — vacancy and for-sale inventory (not lease search)

Unit status tips:

- For sale → `status=for_sale`
- Vacant to rent → `status=vacant` or `available`
- Owner may sell anytime → `status=available_for_sale`
- Full sale pipeline → `status=sale_pipeline`

Do not infer vacancy from the lease list.

## Leases, clients, sales

- `bldg_search_leases` / `bldg_find_lease` / `bldg_get_lease` / `bldg_get_lease_status`
- `bldg_get_lease_ledger_pdf` / `bldg_get_leases_report_pdf`
- `bldg_search_clients` / `bldg_get_client`
- `bldg_search_sales` / `bldg_get_sale`
- `bldg_list_comments`

`balance` and `debt_only` mean arrears through the current month, matching the web app. Unpaid future advance months are not debt.

## Finance and money

Money writes create a draft. A human approves them in the web app before funds move.

- `bldg_list_expenses` / `bldg_get_expense` — organization cashbook
- `bldg_propose_create_expense` / `bldg_propose_update_expense` / `bldg_propose_delete_expense`
- `bldg_propose_settle_lease_payment` — one lease ledger month
- `bldg_propose_settle_electric_debt` — meter debt period
- `bldg_list_actions` / `bldg_get_action` — pending queue

Prefer dedicated tools over `bldg_propose_action`. Money fields must be decimal **strings**. Never claim funds moved until a human approves.

## Other writes

These also go through propose tools and approval:

- `bldg_propose_create_location` / `bldg_propose_update_location`
- `bldg_propose_create_unit` / `bldg_propose_update_unit`
- `bldg_propose_create_parking` / `bldg_propose_update_parking`
- `bldg_propose_create_meter` / `bldg_propose_update_meter`
- `bldg_propose_create_lease`
- `bldg_propose_set_lease_active`
- `bldg_propose_update_lease_notes`
- `bldg_propose_send_lease_report_email`
- `bldg_propose_add_comment`

Pass an idempotency key when a retry is possible.

## Agent skills

Workflow skills live in [skills/](../skills/) and at [https://avium.solutions/skills/](https://avium.solutions/skills/).
