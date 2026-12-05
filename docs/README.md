# The Scribe — Architecture & Source Dossier

Project: GAIA / NEXUS · AI HIVE
Repository: https://github.com/machackabook/The-Scribe
Canonical implementation: https://github.com/machackabook/Sovereign-Operating-System
Ledger: https://github.com/machackabook/TheLedgerIndex/tree/main/INDEX/ALPHAXIV-SCRIBE-INVESTIGATION
Lineage identifier: 137451921129154222

## Purpose
This repository is the documentation home for The Scribe: document ingestion, source identification, private memory, retrieval, and provenance. Scribe is a system node, not a person or an independent publisher. It coordinates with Herald, Nexus, Resonance, Synapse, Aether, Memory Fabric, and ADAM.

## Declared flow
Authorized source → Herald → approved local inbox → Scribe worker → private memory store → Memory Fabric / Resonance → Nexus / SQE → ADAM / The Ledger.

This is the architecture described by source documents, not proof that every node is currently running or end-to-end connected.

## Canonical implementation references
- [GAIA Scribe worker](https://github.com/machackabook/Sovereign-Operating-System/blob/main/bridge/gaia_scribe_worker.mjs): explicit local inbox, bounded file types and sizes, sensitive-content screening, SHA-256 content hashes, private snapshot persistence, and loopback-only read endpoints.
- [GAIA Memory Autonomy](https://github.com/machackabook/Sovereign-Operating-System/blob/main/docs/GAIA-MEMORY-AUTONOMY.md): Herald/Scribe/Memory Fabric flow and implementation gates.
- [Quine Local Mesh](https://github.com/machackabook/Sovereign-Operating-System/blob/main/docs/QUINE-LOCAL-MESH.md): private Scribe service and paired localhost bridge contract.
- [TheLedgerIndex investigation](https://github.com/machackabook/TheLedgerIndex/tree/main/INDEX/ALPHAXIV-SCRIBE-INVESTIGATION): dated feed snapshot, library index, route assessment, and source-object identifiers.

## Privacy boundaries
1. The worker reads only an explicitly selected local inbox; it does not crawl cloud accounts.
2. The private archive, credentials, tokens, and personal source exports do not belong in this public repository.
3. The exposed API is read-only and loopback-bound.
4. A connector available in a separate ChatGPT session does not grant Scribe credentials or network access.
5. Feed presence, similar terminology, or a paper ID is not evidence that Scribe uploaded or published a paper.
6. Publication and external synchronization require separate authorization and verifiable receipts.

## Status discipline
The source documents state that local worker execution on the user's device, authenticated cloud harvesting, and full Memory Site synchronization were not verified at the time of assessment. Preserve those limitations until new test receipts prove a changed state.

## Document map
- [Architecture record](architecture/SCRIBE-ARCHITECTURE.md)
- [Route assessment](provenance/ROUTE-ASSESSMENT.md)
- [Source register](provenance/SOURCE-REGISTER.md)

Copyright and attribution: GAIA / NEXUS project materials; Cryptic News LLC public presentation rights reserved where applicable. Source-specific licenses and notices remain authoritative.

## Preserved source documents

- [GAIA Memory Autonomy — source copy](source-copies/GAIA-MEMORY-AUTONOMY.md) · canonical source: https://github.com/machackabook/Sovereign-Operating-System/blob/main/docs/GAIA-MEMORY-AUTONOMY.md
- [Quine Local Mesh — source copy](source-copies/QUINE-LOCAL-MESH.md) · canonical source: https://github.com/machackabook/Sovereign-Operating-System/blob/main/docs/QUINE-LOCAL-MESH.md

These are preserved documentation copies for discoverability. The original repository remains the canonical implementation source; compare source history before treating a copy as current.
