# Cartridge Registry

Platform capability. Each cartridge conforms to `CartridgeRegistryEntry`
(`core/registry/types.ts`) and assembles capability from the other registries —
objects, sources, connectors, intelligence objects, rules, prompts, workflows,
widgets, permissions, metrics. **The kernel never knows industries; cartridges
do.** The runtime manifest lives in the kernel repo under `cartridges/`; this is
the registry index.

## Entries
| key | status | notes |
|---|---|---|
| cooperative_markets | proposed | First implementation. Credit unions ↔ innovation companies; discovery→…→monitoring relationships. Objects/sources/IOs seeded across this store. |
| hospitality | active (demo) | Example cartridge in `cartridges/hospitality` — not a product. |
| wealth | active (demo) | Example cartridge in `cartridges/wealth` — not a product. |
| field_service | active (demo) | Example cartridge in `cartridges/field_service` — not a product. |

## Cooperative Markets — registry wiring (seed)
- Objects: institution, call_report, executive, startup, cuso, fund, investment,
  regulation, product (see `objects/MASTER_OBJECT_REGISTRY.md`).
- Sources: ncua_call_reports, ncua_locator, ncua_regulations, federal_register,
  ffiec, sec_edgar, fcu_act (see `sources/SOURCE_REGISTRY.csv`).
- Intelligence: executive_brief, market_card, opportunity, risk_alert,
  innovation_alert, board_memo, relationship_recommendation, two_dollar_bill.
- Manifest + rules/workflows/widgets: to be authored in the kernel repo
  (`cartridges/cooperative_markets/`, ACTIVE_BUILD #4).
