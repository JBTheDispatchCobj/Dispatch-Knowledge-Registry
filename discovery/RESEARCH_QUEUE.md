# Discovery / Research Queue

Dispatch should continuously expand and get better at finding knowledge. Each
candidate conforms to `DiscoveryCandidate` (`core/registry/types.ts`) and is
persisted in `discovery_candidates` (kernel migration `0015`).

## Pipeline
`discovered → qualified → connector_defined → parser_defined → entities_mapped →
intelligence_mapped → cartridge_assigned → promoted`

On `promoted`, the candidate becomes a `SourceRegistryEntry` (+ `ConnectorSpec`)
and its `promoted_source_key` is set.

## Queue (seed — from the v1 connector draft, to qualify)
| candidate | type | stage | notes |
|---|---|---|---|
| State CU Regulators (per-state) | regulator | discovered | 50 states; one connector pattern, per-state sources |
| CU websites / press rooms | institution_official | discovered | discovery + entity/relationship extraction |
| CU RSS feeds | rss | discovered | low-cost freshness signal |
| CUSO registries | vendor | discovered | vendor/CUSO entity discovery |
| Core marketplaces | vendor | discovered | product + integration discovery |
| Vendor docs / trust pages | vendor | discovered | product capability + compliance claims |
| Podcasts / conferences | press | discovered | executive signals, market narrative |
| Patent / trademark DBs | official_filing | discovered | innovation-company IP signals |
| Economic data feeds | government | discovered | macro context for peer analysis |
| Court decisions | government | discovered | enforcement/legal risk |
| Trade associations | trade_association | discovered | membership, events, market density |
| MCP servers (registry) | api | discovered | connector-as-MCP discovery |

## Discovery inputs to keep scanning
New APIs · new publications · new regulators · new podcasts · new conferences ·
new marketplaces · new communities · new open data · new MCP servers.
