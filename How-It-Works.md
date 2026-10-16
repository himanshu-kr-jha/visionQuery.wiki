# How It Works

This page follows one Question through the whole system.
Capitalised words are defined in the [Glossary](Glossary).

## Before anyone asks anything

**Cameras** are added by URL, or publish their stream into the system, through MediaMTX, a media server that every other part reads from.

**Footage** is recorded continuously.
A recorder copies each camera's stream to disk in fixed five-minute segments without decoding it, stamping time from an NTP-anchored clock so every camera agrees on what "15:04:12" means.
If a camera drops out, that period is stored as a **Gap**.

**Perception workers** decode every camera about eight times a second on the GPU and send the frames, batched across cameras, to Triton for person detection.
A tracker per camera turns detections into **Tracks**: one Track is one person, seen continuously by one camera.
For each Track a few **Keyframes** are kept (the clearest views of the person), and each Keyframe gets two embeddings: one for re-identifying the same person on another camera, and one (CLIP) that can be compared with text like "red jacket".
Tracks are written to the memory the moment they start, so someone still on camera is already searchable.

A **linker** runs in the background, joining Tracks on different cameras into **Visits**: one person's continuous stay on the site.
It only joins two Tracks when it is confident, using both appearance and the camera map: which cameras are reachable from which (**Adjacency**), and how long that walk takes.
It prefers leaving a Visit in pieces to wrongly merging two people.

## An Operator asks

> "Where did the man in the red jacket go after gate 2 yesterday afternoon?"

The **Reasoner**, a language model running on the same machine, turns the Question into calls to a fixed set of tools:

1. `resolve_area("gate 2")` gives the cameras covering that **Area**.
2. `find_candidates("man in a red jacket", area, yesterday 12:00 to 18:00)` compares the text with Keyframe embeddings and returns ranked **Candidates**.
3. The Operator looks at the Keyframes and confirms the right man.
   That Track becomes the **Anchor**.
   (They could also have uploaded a photo, or clicked him in the Footage.)

## Following him

`follow(anchor)` starts from the Anchor's Visit and searches outward, forward and backward in time, across adjacent cameras, for Tracks the linker was not confident enough to join.
Each is proposed as a **Link**.

An investigator confirms or rejects each proposed Link.
Their decision is an **Assertion**: the system never overrides it.
A rejected pair is never linked again by the linker; a confirmed pair is never split.
If someone changes their mind they make a **Withdrawal**, which is recorded rather than erasing anything.

## The Answer

The Reasoner writes an **Answer** from what the tools returned.
Every statement in it cites **Evidence**: a Track, a Link, a span of Footage, or a **Description** (a model's account of what happens in a clip, made only when a Question needs it).
A statement without Evidence is removed before the Answer is shown.

The Answer also states its Gaps:

> He left gate 2 at 14:31 [Keyframe], crossed the yard [clip], and entered the warehouse at 14:33 [clip].
> Camera 4 inside the warehouse was offline from 14:30 to 15:10, so where he went inside cannot be seen.
> He was next seen leaving by the loading dock at 15:12 [clip, Link confirmed by Priya].

Every bracket opens the thing it cites.

## Afterwards

An investigator can save the Anchor, the Visit and the clips into a **Case**.
Footage normally rolls off as the disk fills, and Tracks expire after a configurable period, but nothing in a Case expires until the Case is released.

## What it does not do in v1

- Recognise the same person across days (that needs faces at chokepoints; it is a later layer called **Person**).
- Follow vehicles (Tracks have a **Kind**; v1 tracks people only).
- Live alerts (**Watches**), which come right after v1 and run against the same memory.
- Search for actions across all past Footage ("every time someone climbed the fence"), because Descriptions are made on demand.
