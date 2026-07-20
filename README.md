# Dispatch Knowledge Registry (DKR) — v1

The authoritative **registry store** for Dispatch OS. This holds the *data* of
the five registries; the *spec* and *typed contracts* live in the kernel repo
(`Dispatch_OS_Cooperative_Markets_Repo`):

- Spec: `docs/01_architecture/DISPATCH_KNOWLEDGE_REGISTRY.md`
- Decisions: `docs/01_architecture/adr/ADR-0006`, `ADR-0007`
- Contracts: `core/registry/types.ts` (every entry here conforms to a type there)

Principle: **registries are the source of truth; the kernel executes.** Nothing
in here is industry code — industries exist only through cartridges.

## Layout
```
sources/        Source Registry     -> SourceRegistryEntry
connectors/     Connector Registry  -> ConnectorSpec  (normalize only, no logic)
objects/        Object Registry      -> ObjectRegistryEntry
intelligence/   Intelligence Registry-> IntelligenceObjectSpec
cartridges/     Cartridge Registry   -> CartridgeRegistryEntry
discovery/      Research queue        -> DiscoveryCandidate
```

## How the kernel consumes it
1. Load registry entries (typed by `core/registry/types.ts`).
2. Source + Connector entries drive ingestion → the truth layer
   (`SourceDocument` → assertions).
3. Object + Intelligence entries define what is understood and manufactured.
4. Cartridge entries assemble capability from the above.
5. Discovery promotes new candidates into Source + Connector registries.
Operational state (`connector_runs`, `discovery_candidates`) persists in the
kernel DB via migration `0015`.

## Status of v1
Seed stage. Real entries: NCUA (Call Reports, Locator, regulations), FFIEC, SEC
EDGAR, Federal Register. The bulk of `connectors/100_CONNECTORS.csv` is
placeholder rows (e.g. "State CU Regulator 1") to be qualified through the
discovery pipeline before promotion. Do not treat placeholders as live sources.

## Versioning
Entries are versioned individually (`version` field). This store is versioned as
a whole by its folder name (`_v1`); breaking schema changes bump it and are
recorded as an ADR in the kernel repo.
