# Glossary

A quick reference to the project's language.
The definitive, complete definitions, including the words to avoid for each term, are in [`CONTEXT.md`](https://github.com/himanshu-kr-jha/visionQuery/blob/develop/CONTEXT.md).
Code, APIs, UI text and docs use these words exactly.

## Who and where

| Term | In short |
|---|---|
| **Deployment** | One owner's complete installation: cameras, Footage and everything derived. |
| **Owner** | The single party a Deployment belongs to. |
| **Operator** | A named person using the Deployment, as a viewer or an investigator. |
| **Visual Data** | Frames, Footage, crops and embeddings. Never leaves the Deployment. |
| **Reasoner** | The language model that turns Questions into tool calls and writes Answers. Local by default. |

## Memory

| Term | In short |
|---|---|
| **Footage** | Recorded video. Rolls off oldest first when space runs out. A clip is a span of Footage. |
| **Keyframe** | A still crop showing how a person looked in a Track. Outlives its Footage. |
| **Description** | A model's account of what happens in a span of Footage, made on demand. An interpretation, never a fact. |
| **Case** | An investigator's saved investigation. Nothing in it expires until released. |

## Place

| Term | In short |
|---|---|
| **Area** | A named place, like "gate 2", covered by one or more cameras. |
| **Adjacency** | A walk between two cameras' views passing no other camera, with how long it takes. Overlapping views have a walk of zero. |

## Asking

| Term | In short |
|---|---|
| **Question** | What an Operator asks, in their own words. |
| **Answer** | Statements, each resting on Evidence, plus the Gaps that limit them. |
| **Evidence** | What a statement rests on: a Track, Link, Description or span of Footage. Always openable. |
| **Gap** | A place and time the Deployment could not see. Always stated. |
| **Candidate** | A Track offered as "is this who you mean?". |
| **Anchor** | The Track an Operator confirmed is the person they mean. Following starts here. |
| **Watch** | A standing Question answered whenever it becomes true. After v1. |
| **Alert** | One occasion a Watch became true. |

## Identity

| Term | In short |
|---|---|
| **Track** | One person continuously seen by one camera. Open while seen, closed when lost. Never revised. |
| **Kind** | What a Track is of: person (v1), later vehicle. |
| **Visit** | The belief that a set of Tracks across cameras are one person during one stay. Revisable. |
| **Link** | A belief about whether two Tracks are the same person: inferred, confirmed or rejected. |
| **Following** | Searching outward from an Anchor's Visit for Tracks the linker missed. |
| **Assertion** | An investigator's confirmed or rejected Link, Adjacency or Case. Never overridden by inference. |
| **Rejection** | An Assertion that two Tracks are not the same person. |
| **Withdrawal** | Taking back an Assertion. Recorded, never erasing. |
| **Contradiction** | Assertions that cannot all be true. Shown to investigators, never auto-resolved. |
| **Person** | A durable identity across days. Not in v1. |
