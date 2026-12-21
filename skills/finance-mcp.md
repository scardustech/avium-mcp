---
name: finance-mcp
description: Use MCP finance tools for org maintenance expenses, lease rent settles, and electric debt settles — collect required fields, propose HITL drafts, and never claim money moved until /actions/ approval.
---

# Finance & accounting via MCP

## When to use

The user (building management company / Finance / Org Admin) wants the assistant to:

- Record **organization operating expenses** (maintenance, repairs, vendors, insurance, …)
- Queue a **lease rent payment** for one ledger month
- Queue an **electric / meter debt settle**

Works the same in **single-tenant** and **multi-tenant** deployments: auth binds the session to one org database; tools never cross tenants.

## Roles & access

| Capability | Who |
|------------|-----|
| List / get expenses | Staff with expense read (typically any authenticated staff key with scope) |
| Propose create/update/delete expense | **Finance** or **Org Admin** API key / OAuth principal |
| Propose lease / electric settle | Money HITL scopes (Finance or Org Admin) |
| Approve drafts | Human in web **Finance & Accounting → Approvals** (`/actions/`) |

If a propose returns forbidden / 403, say the connected key needs Finance or Org Admin — do not invent a workaround.

## Conversation goal

1. Collect every **required** field in plain language.  
2. Confirm a one-line summary.  
3. Call the dedicated propose tool.  
4. Return the action `uuid` and tell the user to approve at `/actions/`.  
5. **Never** say money was posted or an expense hit the cashbook until status is executed after human approval.

## Datastrings (mandatory)

| Kind | Shape | Example |
|------|-------|---------|
| Money / amount | decimal **STRING** | `"125.00"` |
| Dates | `YYYY-MM-DD` | `"2026-11-26"` |
| Month filter | `YYYY-MM` | `"2026-11"` |
| Lease id | `LS-XXXXX` (preferred) or UUID | `"LS-A1B2C"` |
| Location / expense / meter | UUID from a prior search/get | |
| Idempotency-Key | stable string ≤128 chars on retries | |

Never send money as a JSON number/float.

Some clients prefix tools: `bldg-mgm__bldg_list_expenses`.

---

## A) Organization expenses (maintenance cashbook)

Use for **company costs** when fixing/maintaining buildings (plumber, materials, insurance), not tenant rent.

### Read

1. `bldg_capabilities` (once per session).  
2. `bldg_list_expenses` — optional filters: `month`, `category`, `location`, `q`, `from`/`to`, `limit`/`offset`.  
3. `bldg_get_expense` — one UUID from the list.

### Create — required checklist

| Field | Ask if missing |
|-------|----------------|
| **expense_date** | “What date should this expense use (YYYY-MM-DD)?” |
| **amount** | “How much was paid / billed?” → send as `"350.00"` |
| **description** | “Short description (e.g. Replace lobby pump seal)?” |

### Optional

| Field | Notes |
|-------|-------|
| **category** | `utilities` \| `maintenance` \| `insurance` \| `taxes` \| `salaries` \| `marketing` \| `professional` \| `supplies` \| `other` — default toward `maintenance` for building fixes |
| **vendor** | Contractor / shop name |
| **notes** | Receipt number or file reference (receipt **upload is web-only**) |
| **location_uuid** | From `bldg_search_locations` / `bldg_get_location`. Omit for company-wide (org admin). |

### Steps (create)

1. Resolve location if the user named a building.  
2. Collect date, amount, description (+ category/vendor when useful).  
3. Recap:  
   > Propose **maintenance** expense **€350.00** on **2026-11-20** for **Replace lobby pump** at **River Plaza**. Proceed?  
4. After yes: `bldg_propose_create_expense` with `summary` for approvers.  
5. Tell them: approve under `/actions/`; attach/confirm receipt in web **Finance & Accounting → Expenses** if needed.

### Update / delete

- `bldg_propose_update_expense` — `expense_uuid` from list/get; partial fields OK; `location_uuid=""` clears to company-wide.  
- `bldg_propose_delete_expense` — Org Admin approval path; confirm destructive intent first.

### Rules (expenses)

- Prefer dedicated expense tools over generic `bldg_propose_action`.  
- Receipt binaries are **not** uploadable via MCP — put refs in `notes`; human attaches in UI.  
- Do not confuse org expenses with tenant rent or meter debt settles.

---

## B) Incoming lease rent (one month HITL)

MCP settles **one ledger month per propose**. For multi-month lumps, prefer web **Finance & Accounting → Record payment**.

### Steps

1. Find the lease: `bldg_search_leases` / `bldg_find_lease` / `bldg_get_lease`.  
2. Confirm which **month** + **year** and whether amount is full remaining or partial.  
3. Recap, then `bldg_propose_settle_lease_payment`:  
   - `lease_id` (LS-…)  
   - `month` 1–12, `year`  
   - `summary`  
   - optional `amount_paid` STRING, `payment_date`, `notes`  
4. Point to `/actions/` — do not claim paid until approved.

---

## C) Electric / meter debt settle (HITL)

1. Prefer `meter_uuid` from `bldg_get_lease` (or lease + meter context).  
2. Period: `month`+`year` **or** `period="YYYY-MM"`.  
3. `bldg_propose_settle_electric_debt` with `summary`.  
4. Approve at `/actions/`.

---

## Queue hygiene

- After proposing: share action `uuid` and `status=pending`, `hitl=true`.  
- `bldg_list_actions` / `bldg_get_action` to check queue (filter pending).  
- Retries: same `idempotency_key` to avoid duplicate drafts.  
- Unsure of payload → `bldg_action_schema`, then prefer dedicated tools.

## Not on MCP (use web)

- Multi-month / lump **Record payment** UI  
- **Outgoing client bills** (`/client-bills/`)  
- Expense **receipt file upload**

## Example dialogue (maintenance expense)

User: “We paid the plumber 180 euro yesterday for the basement leak at River Plaza.”  
Assistant: searches location → “Date **2026-11-25**, amount **180.00**, category **maintenance**, vendor **plumber**, description **Basement leak repair** at **River Plaza**. Propose for approval?”  
User: “Yes.” → `bldg_propose_create_expense` → “Queued action `…`. Approve under Finance & Accounting → Approvals. Attach the receipt on the expense in the web if you have it.”

## Example dialogue (rent)

User: “Mark LS-9F2A1 March 2026 rent paid.”  
Assistant: get lease → “Propose settle **LS-9F2A1** ledger **2026-03** for full remaining. Proceed?” → `bldg_propose_settle_lease_payment` → `/actions/`.
