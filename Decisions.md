# Decisions

Every decision that is hard to reverse, surprising without context, and the result of a real trade-off is recorded as an ADR in [`docs/adr/`](https://github.com/himanshu-kr-jha/visionQuery/tree/develop/docs/adr).
This page is an index; the ADRs themselves give the reasons and the rejected alternatives.

| ADR | Decision | Why, in one line |
|---|---|---|
| [0001](https://github.com/himanshu-kr-jha/visionQuery/blob/develop/docs/adr/0001-one-owner-per-deployment.md) | One Owner per Deployment | Cross-camera questions are simplest when the whole installation is one searchable world. |
| [0002](https://github.com/himanshu-kr-jha/visionQuery/blob/develop/docs/adr/0002-visual-data-never-leaves-the-deployment.md) | Visual Data never leaves; the Reasoner is pluggable, local by default | A closed system is a promise to the Owner; a remote Reasoner may see text, never pixels. |
| [0003](https://github.com/himanshu-kr-jha/visionQuery/blob/develop/docs/adr/0003-layered-identity-track-visit-person.md) | Identity is layered: Track, Visit, Person | On CCTV, faces are missing exactly where following matters, so appearance carries v1. |
| [0004](https://github.com/himanshu-kr-jha/visionQuery/blob/develop/docs/adr/0004-confident-linking-plus-following-and-final-assertions.md) | Confident linking always, Following on demand, Assertions final | The linker never has to be bold, and people are never overruled by a model. |
| [0005](https://github.com/himanshu-kr-jha/visionQuery/blob/develop/docs/adr/0005-sized-for-16-to-64-cameras-on-one-box.md) | Sized for 16 to 64 cameras on one box | Most single-owner sites fit; distributed infrastructure would slow v1 badly. |
| [0006](https://github.com/himanshu-kr-jha/visionQuery/blob/develop/docs/adr/0006-one-postgres-with-pgvector-partitioned-by-day.md) | One Postgres with pgvector, partitioned by day | Every search is time-bounded, and one store means Evidence can never dangle. |
| [0007](https://github.com/himanshu-kr-jha/visionQuery/blob/develop/docs/adr/0007-own-python-perception-pipeline-with-no-frame-bus.md) | Own Python perception pipeline, no frame bus | Full control of tracking and time, without the predecessor's bandwidth and GPU waste. |
| [0008](https://github.com/himanshu-kr-jha/visionQuery/blob/develop/docs/adr/0008-watches-are-answered-from-memory.md) | Watches are answered from memory | One perception pipeline serves both Questions and Alerts. |
| [0009](https://github.com/himanshu-kr-jha/visionQuery/blob/develop/docs/adr/0009-reasoner-uses-typed-tools-and-answers-cite-evidence.md) | Reasoner uses typed tools; Answers cite Evidence | Grounding is enforced in code, not hoped for in a prompt. |
| [0010](https://github.com/himanshu-kr-jha/visionQuery/blob/develop/docs/adr/0010-descriptions-are-made-on-demand.md) | Descriptions made on demand | Cost scales with Questions asked, not camera-hours. |
| [0011](https://github.com/himanshu-kr-jha/visionQuery/blob/develop/docs/adr/0011-checksummed-sql-migrations-instead-of-alembic.md) | Checksummed SQL migrations, not Alembic | TimescaleDB and pgvector DDL is natural in SQL. |
| [0012](https://github.com/himanshu-kr-jha/visionQuery/blob/develop/docs/adr/0012-one-runtime-package-every-process-starts-with.md) | One runtime package every process starts with | Settings, scrubbed JSON logs and metrics work the same in every service, and camera credentials never reach the logs. |
| [0013](https://github.com/himanshu-kr-jha/visionQuery/blob/develop/docs/adr/0013-one-image-per-deployment-run-with-compose-and-make-up.md) | One image per Deployment, run with Compose and `make up` | One build and one version for every process, and a start that never runs stale code or skips a failed migration. |

## Changing a decision

Do not silently work against an ADR.
Write a new ADR that supersedes it, explaining what changed, and mark the old one superseded.
