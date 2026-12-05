# Scribe Architecture Record

| Component | Responsibility | Evidence boundary |
|---|---|---|
| Herald | Authorized handoff into an explicitly selected inbox | No broad cloud crawling is implied |
| Scribe | Bounded local ingestion, content hashing, source IDs, private snapshot | Worker source is committed; runtime on device not verified |
| Memory Fabric / Resonance | Source-grounded engram storage, recall, ranking, explicit links | Ranking does not convert an unverified claim into fact |
| Synapse | Interconnection and event-routing layer | Individual runtime routes require separate proof |
| Nexus / SQE | Orchestration and causal/consequence evaluation | UI references do not prove active services |
| ADAM / The Ledger | Gated validation, provenance, append-only receipts | Promotion follows Observe → Propose → Validate → Promote |

## Worker contract
The current Node worker accepts explicit inbox and store paths, permits Markdown, text, JSON, and JSONL, bounds directory traversal and file size, screens unsafe filenames and sensitive-looking content, hashes content with SHA-256, and stores records with private visibility. It exposes GET-only status/search routes on loopback.

## Retrieval bridge
The Quine bridge is a separate local process. It forwards selected read-only status/search requests after pairing. Do not bind it to a public interface or assume a hosted browser can reach localhost.

## Non-goals
- No implicit AlphaXiv publishing.
- No cloud-account crawling.
- No public replication of the private memory corpus.
- No claim that visualization telemetry is physical device telemetry.
- No claim that repository commits reveal every read, clone, or download.

## Verification gates
Run the Node tests in the target environment; start the worker with an authorized local inbox; verify loopback status and bounded search; confirm source IDs, content hashes, and private storage permissions; verify Herald handoff and ADAM receipt end-to-end before claiming production integration.