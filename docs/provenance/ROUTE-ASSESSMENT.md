# Scribe / AlphaXiv Route Assessment

Assessment snapshot: 2026-12-04. Result: no verified Scribe → AlphaXiv publishing route was found in the inspected source set.

## Findings

### Scribe worker
[Source permalink](https://github.com/machackabook/Sovereign-Operating-System/blob/main/bridge/gaia_scribe_worker.mjs)
Observed Git blob SHA-1: 28ecee02545487cf6c46c06be6a807a8c21f1a6c.

The worker header says it watches one explicitly chosen local inbox and does not crawl cloud accounts or publish data. It accepts local paths, ingests bounded local files, hashes content, and exposes read-only loopback APIs. No AlphaXiv client, upload endpoint, publication API, or outbound AlphaXiv call was found in this file.

### Memory autonomy
[Source permalink](https://github.com/machackabook/Sovereign-Operating-System/blob/main/docs/GAIA-MEMORY-AUTONOMY.md)
Observed Git blob SHA-1: d87d72fba5220499c149f92ddf2ebc3610910ac6.

The document records that local worker execution on the user's device, authenticated cloud harvesting, and GAIA Memory Site synchronization were not verified at the time of writing.

### Local mesh
[Source permalink](https://github.com/machackabook/Sovereign-Operating-System/blob/main/docs/QUINE-LOCAL-MESH.md)
Observed Git blob SHA-1: f9c8a94f6bb63fcbd3c9327984d34c571a01cb9d.

It describes a private local Scribe v4 service and paired read-only localhost bridge. It says the Scribe archive should remain private and outside public repositories.

### Other integration references
- [UNIOMNI integration foundation](https://github.com/machackabook/uniomni-singularity/blob/main/INTEGRATION_FOUNDATION.md): architecture/adapter contract; AlphaXiv app-specific adapter marked pending in the inspected document.
- [Cryptic source registry](https://github.com/machackabook/Cryptic/blob/main/compute/SOURCES.json): AlphaXiv appears under requested connectors; automatic execution is false and visibility is public-safe-metadata-only.
- [TheLedgerIndex workflows](https://github.com/machackabook/TheLedgerIndex/tree/main/.github/workflows): inspected workflows did not name AlphaXiv or a paper-upload destination.

## AlphaXiv observations
The 2026-12-04 snapshot recorded 150 For You IDs and 201 Hot IDs, with 3 overlaps and 348 unique IDs across the two returned first pages. Endpoints returned IDs only; they did not expose uploader identity, viewer identity, publication event history, or proof of a Scribe route. The saved library contained 24 unique papers across 8 folders (28 placements). Folder-level not_shared does not prove each paper was never shared elsewhere.

[Full dated snapshot](https://github.com/machackabook/TheLedgerIndex/blob/main/INDEX/ALPHAXIV-SCRIBE-INVESTIGATION/manifests/alphaxiv-snapshot-2026-12-04.json)

## Conclusion and limits
No Scribe → AlphaXiv publishing route is verified by this source set. This does not prove no separate private runtime, unindexed branch, encrypted configuration, or external service exists. No account disconnection, credential revocation, publication deletion, or route containment is claimed.

GitHub does not provide a complete per-folder read/download history. Prospective monitoring can record commits, workflow events, repository-dispatch receipts, and configured webhook events; it cannot reconstruct historical reads/clones that were not logged.