# Intelligence Registry

Every kind of intelligence Dispatch can manufacture. Each conforms to
`IntelligenceObjectSpec` (`core/registry/types.ts`). Everything Dispatch produces
begins as an `IntelligenceObject` (`core/intelligence/types.ts`) and renders into
lenses/channels via `ContentVariant`. A spec never lets an output publish above
the tier of its inputs (`min_input_tier`), and outputs always cite `source_refs`.

## Seed specs
| key | intelligence_type | inputs | min_input_tier | channels |
|---|---|---|---|---|
| io:executive_brief | Executive Brief | institution, observations, calculations | deterministic_calculation | brief, terminal_feed, email |
| io:market_card | Market Card | institution, company, relationship | public_fact | market_feed |
| io:opportunity | Opportunity | relationship, inference, calculation | dispatch_inference | terminal_feed, network |
| io:risk_alert | Risk Alert | regulation, observation, calculation | public_fact | brief, terminal_feed |
| io:innovation_alert | Innovation Alert | company, filing, claim | third_party_claim | market_feed, network |
| io:board_memo | Board Memo | institution, verification, calculation | institution_verified_fact | terminal_feed, email |
| io:relationship_recommendation | Relationship Recommendation | relationship, inference | dispatch_inference | terminal_feed |
| io:two_dollar_bill | $2 Bill | mixed market objects | public_fact | two_dollar_bill |

## Lenses
`role` · `institution` · `person` · `cartridge` · `channel` (see
`core/intelligence/types.ts` `LensType`).

## Rule
"No generated output may become truth without attribution" (DKR). Enforced by
`ContentVariant.source_refs` → the truth objects the variant restates. A
recommendation is an output, not a truth tier (ADR-0007).
