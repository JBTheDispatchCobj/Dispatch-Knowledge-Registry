# Connector Registry — schema

Every connector conforms to `ConnectorSpec` in the kernel's
`core/registry/types.ts`. Connectors **normalize information only — no business
logic.** Extraction is declared as references to registry keys, never inline rules.

## Fields
| Field | Meaning |
|---|---|
| `key` | stable key, e.g. `connector:sec_edgar` |
| `label` | human name |
| `version`, `status` | versioned; `proposed`→`active`→`deprecated`→`archived` |
| `source_key` | the Source Registry entry this ingests |
| `connector_type` | `direct_api` / `bulk_download` / `rss_atom` / `webhook` / `browser_capture` / `manual_upload` / `email_forward` / `structured_extraction` / `partner_feed` / `mcp_server` |
| `authentication` | `none` / `api_key` / `oauth` / … |
| `rate_limits` | free-text or structured limit note |
| `refresh_strategy` | `poll` / `bulk` / `webhook` / `on_demand` |
| `entity_object_keys` | Object Registry keys this connector extracts |
| `relationship_types` | relationship types it can assert |
| `intelligence_object_keys` | Intelligence specs it can trigger |
| `cartridges_impacted` | cartridge keys affected |
| `raw_storage_policy` | how raw artifacts persist (→ `source_documents`) |

## Seed file
`100_CONNECTORS.csv` is the v1 seed. Its columns
(`Name,Location,Uses,ApplicableCartridges`) are a **pre-schema draft** — most
rows are placeholders. Qualification through the discovery pipeline maps each
into a full `ConnectorSpec` before it goes `active`.

## Example (illustrative)
```json
{
  "key": "connector:sec_edgar",
  "label": "SEC EDGAR full-text + Form D",
  "version": 1,
  "status": "proposed",
  "source_key": "source:sec_edgar",
  "connector_type": "direct_api",
  "authentication": "none",
  "refresh_strategy": "poll",
  "entity_object_keys": ["object:company", "object:investment", "object:filing"],
  "relationship_types": ["coop_markets:invested_in", "coop_markets:filed_by"],
  "intelligence_object_keys": ["io:funding_alert"],
  "cartridges_impacted": ["cooperative_markets"],
  "raw_storage_policy": "persist each filing as an immutable source_documents row"
}
```
