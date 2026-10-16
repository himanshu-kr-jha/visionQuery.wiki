# Prior Art

VisionQuery's design draws on two earlier projects by the same team.
Neither is copied wholesale; this page records what was taken and what was deliberately left behind.

## vision-stack

A real-time alerting platform: cameras through MediaMTX, AI models on Triton, rule-based alerts with evidence snapshots.

**Taken:**

- Registering camera paths in MediaMTX through its REST API, and a patched MediaMTX that tolerates undeclared audio tracks instead of dropping the connection.
- A latest-frame-per-camera scheduler that skips stale frames rather than falling behind.
- Per-model configuration of pre-processing, labels and tracker settings.
- Claiming work from Postgres with `FOR UPDATE SKIP LOCKED`.
- An append-only event log with worker-minted IDs, recording what was observed rather than conclusions.

**Left behind, and why:**

- It is an alerting system, not a memory: detections, tracks and embeddings were never stored, so nothing about the past could be searched.
- Frames were software-decoded, JPEG-encoded and broadcast over ZeroMQ to every worker, which threw most of them away.
- Inference was one synchronous call per model per frame with no batching across cameras, at about one frame per second in practice, too slow to track people.
- Timestamps were the time a frame was processed, not when it was captured.
- There was no cross-camera identity at all.

## phyOS

A base layer for recording observations from physical infrastructure, with a strong data model and engineering discipline but no perception or query layer.

**Taken:**

- The camera recorder: copy-only fragmented MP4, epoch-aligned segments, crash recovery, an NTP-anchored clock.
- Separating what a sensor perceived from the revisable belief about what it was: here, Tracks versus Links and Visits.
- Lineage on every derived record and a ledger of what has been processed by which model version, so reprocessing is a query.
- Recording coverage so "not seen" is never confused with "nothing happened": here, Gaps.
- A uv workspace with import-linter contracts, and checksummed append-only SQL migrations.

**Left behind, and why:**

- Signing, hash chains, multi-tenant row-level security and legal retention regimes, which are built for adversarial multi-customer evidence and are not needed for a single owner.
- A single per-customer write lock, which would not keep up with many cameras writing Tracks.
- Running inference only over sealed five-minute segments, which would put a five-minute delay on everything live.
