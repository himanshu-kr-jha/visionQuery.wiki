# Architecture

The shape of the system as designed.
Each choice links to the decision that explains it; see [Decisions](Decisions).

## Data flow

```mermaid
flowchart LR
    cams[Cameras] --> mtx[MediaMTX]
    mtx --> rec[recorder]
    mtx --> perc[perception workers]
    rec --> disk[(Footage segments)]
    rec --> db
    perc <--> triton[Triton on GPU]
    perc --> db[(Postgres<br/>TimescaleDB + pgvector)]
    linker[linker] <--> db
    tools[tools] --> db
    api[api: FastAPI] --> tools
    reasoner[Reasoner] --> tools
    web[web: React] --> api
    web -->|live video| mtx
    api --> reasoner
```

## Components

| Component | Does |
|---|---|
| **MediaMTX** | Receives or pulls every camera stream; everything else reads from it. Serves live video to the browser over WebRTC. |
| **recorder** | Copies streams to disk as epoch-aligned five-minute segments with an NTP-anchored clock, indexes them, and records Gaps. Never decodes. |
| **perception workers** | Lease cameras, decode on the GPU at about 8 fps, batch detection across cameras through Triton, track per camera, pick Keyframes, embed them, write Tracks. No frame bus between processes ([0007](https://github.com/himanshu-kr-jha/visionQuery/blob/develop/docs/adr/0007-own-python-perception-pipeline-with-no-frame-bus.md)). |
| **Triton** | Serves the detection, ReID and CLIP models with dynamic batching. |
| **linker** | Infers confident Links continuously, and runs Following on demand ([0004](https://github.com/himanshu-kr-jha/visionQuery/blob/develop/docs/adr/0004-confident-linking-plus-following-and-final-assertions.md)). |
| **Postgres** | The whole memory: Tracks, embeddings, Links, Assertions, Gaps, Cases, partitioned by day ([0006](https://github.com/himanshu-kr-jha/visionQuery/blob/develop/docs/adr/0006-one-postgres-with-pgvector-partitioned-by-day.md)). |
| **tools** | The typed operations every Question is answered through, each returning Evidence ([0009](https://github.com/himanshu-kr-jha/visionQuery/blob/develop/docs/adr/0009-reasoner-uses-typed-tools-and-answers-cite-evidence.md)). |
| **Reasoner** | Pluggable language model, local by default; turns Questions into tool calls and builds Answers ([0002](https://github.com/himanshu-kr-jha/visionQuery/blob/develop/docs/adr/0002-visual-data-never-leaves-the-deployment.md)). |
| **api** | FastAPI over `tools`, plus camera management and Footage playback. |
| **web** | React and TypeScript app for Operators, with API types generated from the API's OpenAPI schema. |

The chat and the buttons are two front ends to the same tools: clicking "follow" in the UI and the Reasoner deciding to follow call the same operation.

## Code layout

One repository: a `uv` workspace of Python packages, plus `web/`.

| Package | Owns |
|---|---|
| `memory` | The domain model and the only code that touches Postgres, including the embedding search module. |
| `tools` | The typed operations shared by the API and the Reasoner. |
| `perception` | Perception workers. |
| `linker` | Linking and Following. |
| `recorder` | Footage recording and indexing. |
| `reasoner` | The Reasoner interface and the Answer builder. |
| `api` | The HTTP API. |

Boundaries are enforced by import-linter in CI:

- `perception` and `recorder` never import `reasoner` or `api`.
- Only `memory` imports the database driver.
- `reasoner` reaches the memory only through `tools`.

## Scale

Sized for 16 to 64 cameras on one machine with one or two GPUs, developed on a single 24 GB GPU ([0005](https://github.com/himanshu-kr-jha/visionQuery/blob/develop/docs/adr/0005-sized-for-16-to-64-cameras-on-one-box.md)).
There is no message broker and no second data store.
Workers lease cameras, so they could later spread across machines without redesign.

## Invariants

These hold everywhere and are checked in review:

- Visual Data never leaves the Deployment.
- Tracks are never revised; identity changes only through Links.
- Inference never overrides an Assertion.
- Every statement in an Answer cites Evidence, and relevant Gaps are always stated.
- Descriptions are presented as a model's interpretation.
- Alerts come from Watches over the memory, never from rules over raw frames.
- Time comes from the recorder's timebase, not from when a frame was processed.
