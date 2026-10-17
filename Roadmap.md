# Roadmap

## v1 definition of done

An investigator can ask "where did the man in the red jacket go after gate 2 yesterday afternoon?", pick the right person from Candidates, follow him across cameras, confirm or reject each proposed Link, and get an Answer whose every statement opens to its Evidence and which states its Gaps.

The full plan is [`docs/plan/v1.md`](https://github.com/himanshu-kr-jha/visionQuery/blob/develop/docs/plan/v1.md).
Progress is tracked in the GitHub milestone [v1.0.0](https://github.com/himanshu-kr-jha/visionQuery/milestone/1): each milestone below is an issue, and its tasks are sub-issues.

## Milestones

| Milestone | Issue | Ends with this demo | Status |
|---|---|---|---|
| **M0 Scaffold** | [#1](https://github.com/himanshu-kr-jha/visionQuery/issues/1) | The stack starts healthy with fake cameras, and CI enforces every quality gate. | Done |
| **M1 Cameras and Footage** | [#10](https://github.com/himanshu-kr-jha/visionQuery/issues/10) | Add cameras, watch live, scrub back through Footage, see Gaps. | Next |
| **M2a Model spike** | [#18](https://github.com/himanshu-kr-jha/visionQuery/issues/18) | Every model chosen by measurement on the dev GPU, plus an evaluation set of people labelled across cameras. | Planned |
| **M2 Perception** | [#25](https://github.com/himanshu-kr-jha/visionQuery/issues/25) | Tracks with Keyframes appear live for every camera. | Planned |
| **M3 Finding people** | [#35](https://github.com/himanshu-kr-jha/visionQuery/issues/35) | Describe a person, get Candidates, set an Anchor. | Planned |
| **M4 Linking and Following** | [#41](https://github.com/himanshu-kr-jha/visionQuery/issues/41) | Follow an Anchor across cameras, confirm and reject Links. | Planned |
| **M5 Reasoner and Answers** | [#51](https://github.com/himanshu-kr-jha/visionQuery/issues/51) | The v1 definition of done. | Planned |
| **M6 Cases and retention** | [#58](https://github.com/himanshu-kr-jha/visionQuery/issues/58) | Cases protect Footage from expiry, and Answers say what has expired. | Planned |

Each milestone ends in something demonstrable end to end, not a finished layer.

**Hardening** ([#86](https://github.com/himanshu-kr-jha/visionQuery/issues/86)) collects review follow-ups that make finished work more robust; it never blocks a milestone.

## After v1

- **Watches and Alerts**: standing Questions over the memory.
- **Live follow**: Following that keeps up with someone on camera right now.
- **More Kinds**: vehicles first.
- **Person**: identity across days, from faces at chokepoints, layered over Visits.
