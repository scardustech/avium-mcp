# Data strings (MCP)

AI tools must use these shapes — especially money and area — or validation fails.

| Field | Shape | Example |
|-------|--------|---------|
| money / amounts | decimal **string**, 2 places | `"648.00"` |
| sqm / areas | decimal **string** | `"85.50"` |
| dates | ISO date | `"2026-03-15"` |
| boolean flags | tool bool | `true` / `false` |
| lease_id | `LS-XXXXX` (preferred) or UUID | `"LS-00421"` |
| location | UUID or name substring | `"River Plaza"` |
| unit / location / action UUID | UUID from a prior search | — |
| client_id | 12-character id from search | — |
| Idempotency-Key | 128 characters or fewer | `"pay-ls00421-2026-03"` |

**Never** send money or sqm as JSON numbers or floats.

Some clients prefix tool names: `bldg-mgm__bldg_search_units`.
