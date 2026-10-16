# VisionQuery

VisionQuery watches every camera on a site and remembers every person it sees, so you can ask it about the past in plain words.

> "Where did the man in the red jacket go after gate 2 yesterday afternoon?"

It finds the people who match, lets you pick the right one, follows them from camera to camera, and answers with stills and clips you can open and check.
When it could not see something (a camera was offline, the Footage has expired, nobody covers that corridor) it says so, instead of pretending nothing happened.

It is a closed system: one installation per owner, on the owner's own hardware.
No video, image or embedding ever leaves it.

## Status

**In development towards v1.**
The design is settled and recorded; implementation starts with the scaffold milestone.
Live progress is in the [issues](https://github.com/himanshu-kr-jha/visionQuery/issues?q=is%3Aissue+label%3Amilestone) and on the [Roadmap](Roadmap).

## Read in this order

1. [How It Works](How-It-Works): one Question followed from camera to Answer.
2. [Glossary](Glossary): the words this project uses, and the ones it avoids.
3. [Architecture](Architecture): components, data flow and code layout.
4. [Decisions](Decisions): why it is built this way.
5. [Roadmap](Roadmap): what v1 is and how far along it is.
6. [Development Workflow](Development-Workflow): how work is planned, tested, reviewed and released.
7. [Setup](Setup): running it yourself.
8. [Prior Art](Prior-Art): what was learned from earlier projects.

## Source of truth

This wiki explains; the repository decides.
Where they differ, these files win:

| File | Holds |
|---|---|
| [`CONTEXT.md`](https://github.com/himanshu-kr-jha/visionQuery/blob/develop/CONTEXT.md) | The glossary |
| [`docs/adr/`](https://github.com/himanshu-kr-jha/visionQuery/tree/develop/docs/adr) | Architecture decisions |
| [`docs/plan/v1.md`](https://github.com/himanshu-kr-jha/visionQuery/blob/develop/docs/plan/v1.md) | The v1 plan |
| [`CLAUDE.md`](https://github.com/himanshu-kr-jha/visionQuery/blob/develop/CLAUDE.md) | Working rules, commands and conventions |
