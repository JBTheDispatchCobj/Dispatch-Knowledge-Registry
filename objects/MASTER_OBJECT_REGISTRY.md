# Master Object Registry

Target 300–500 object types. Each conforms to `ObjectRegistryEntry`
(`core/registry/types.ts`): a `domain`, an `object_class`
(`core_primitive` | `cartridge_entity`), and a `schema_ref` pointing at the
authoritative schema. Universal objects point at a core type; vertical nouns
point at a cartridge entity_type. **No vertical noun becomes a core primitive.**

## Domains
Institutions · People · Startups · Vendors · Products · Relationships ·
Regulations · Investments · Intelligence Objects · Cartridges · Workflows

## Seed mapping (universal primitives already in `core/`)
| key | domain | class | schema_ref |
|---|---|---|---|
| object:organization | Institutions | core_primitive | `core/types.ts` Organization |
| object:workspace | Institutions | core_primitive | `core/types.ts` Workspace |
| object:person | People | core_primitive | `core/profile/types.ts` PersonalProfile |
| object:entity | (generic) | core_primitive | `core/types.ts` Entity |
| object:relationship | Relationships | core_primitive | `core/relationships/types.ts` Relationship |
| object:source_document | (provenance) | core_primitive | `core/truth/types.ts` SourceDocument |
| object:observation | (truth) | core_primitive | `core/truth/types.ts` Observation |
| object:claim | (truth) | core_primitive | `core/truth/types.ts` Claim |
| object:calculation | (truth) | core_primitive | `core/truth/types.ts` Calculation |
| object:inference | (truth) | core_primitive | `core/truth/types.ts` Inference |
| object:verification | (truth) | core_primitive | `core/truth/types.ts` Verification |
| object:intelligence_object | Intelligence Objects | core_primitive | `core/intelligence/types.ts` IntelligenceObject |
| object:work_item | Workflows | core_primitive | `core/types.ts` WorkItem |
| object:outcome | Workflows | core_primitive | `core/types.ts` Outcome |

## Seed mapping (Cooperative Markets cartridge entities — to define)
| key | domain | class | schema_ref |
|---|---|---|---|
| object:institution | Institutions | cartridge_entity | `cooperative_markets:credit_union` |
| object:call_report | Institutions | cartridge_entity | `cooperative_markets:call_report` |
| object:executive | People | cartridge_entity | `cooperative_markets:executive` |
| object:startup | Startups | cartridge_entity | `cooperative_markets:innovation_company` |
| object:cuso | Vendors | cartridge_entity | `cooperative_markets:cuso` |
| object:fund | Investments | cartridge_entity | `cooperative_markets:fund` |
| object:investment | Investments | cartridge_entity | `cooperative_markets:investment` |
| object:regulation | Regulations | cartridge_entity | `cooperative_markets:regulation` |
| object:product | Products | cartridge_entity | `cooperative_markets:product` |

The remaining ~470 objects are added through the discovery pipeline and cartridge
authoring; this seed anchors the mapping so nothing is invented twice.
