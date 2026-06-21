---
name: intake
description: >
  The threshold gate that fires the moment any external skill, contract, or constraint
  arrives from another builder — before fuse-delta opens, before any merge begins. Not a
  replacement for fuse-delta; its feeder. Resolves three questions in order — material type,
  staffed-or-absent territory, and decomposition of multi-function inputs — and from those
  answers determines HOW the incoming material is processed: Mode A fusion, straight adoption,
  adapt-and-install, or discard. Invoke with /intake, "a friend shared a skill", "I have a new
  skill from someone", "intake this", "what do I do with this incoming skill", or any moment a
  skill arrives from outside your own ecosystem and the question is how to bring it in cleanly.
  Without this gate, the orientation work runs implicitly and slowly inside the session; with
  it, the mode is known in two minutes and fuse-delta arrives already pointed.
triggers:
  - /intake
  - a friend shared a skill
  - I have a new skill from someone
  - intake this
  - what do I do with this incoming skill
  - someone shared this skill
  - bring this skill in
  - new external skill
scope: global
version: 1.0
date: 2026-06-20
author: meet.venkat1@gmail.com
---

# Intake

The threshold every external skill crosses before it is allowed near the ecosystem.

Not a scanner. Not a merger. Not fuse-delta. A short, cold orientation gate that runs the
moment something arrives from another builder and answers a single governing question before
any deeper machinery turns: *how should this be processed at all?*

The core recognition behind this skill: the work of bringing an external skill in cleanly is
mostly orientation, and orientation done implicitly is slow. When a friend shares a skill, the
instinct is to drop it straight into the session and start fusing. But fuse-delta is the wrong
first move — it assumes a comparison surface that may not exist. A skill addressing absent
territory has nothing to fuse against. A skill spanning three functions cannot be fused as one
object. The back-and-forth that consumes an intake session is almost always the live, unstructured
answering of three questions that could have been answered in two minutes at the threshold. This
skill names that threshold so the orientation is fast and explicit, and so fuse-delta — when it
runs at all — arrives already knowing its mode and its targets.

The deeper recognition: **fuse-delta is not always the right tool, and intake is the gate that
decides whether it runs.** Fuse-delta is the cross-instance merge mechanism. It is correct only
when the incoming material is a true peer of something installed — same territory, possibly
different resolution. For absent territory there is no merge, only an adoption decision. For
multi-function material there is no single merge, only a decomposition into pieces each of which
gets its own verdict. Intake is upstream of all of this. It is the organ that points.

---

## The Three Questions

Answered in order. Each one's answer determines whether the next is even asked.

### Question 1 — What type of material is this?

Classify the incoming object before comparing it to anything. The type determines the comparison
surface, and comparing against the wrong surface is the original error of a rushed intake.

The recurring types:

- **Skill file** — a defined function with frontmatter and a body. The most common. Compares
  against installed skills of the same functional domain.
- **Contract variant** — a UI contract, interface contract, or living constraint map. Compares
  against the corresponding installed contract.
- **Session extract** — a friction log, an extraction batch, raw resolved constraints. Compares
  against memory and against the skills those constraints would thicken.
- **Loose fragment** — mid-thought residue, an unstructured idea, a partial. Has no comparison
  surface yet; routes to spinal-column or forging before any intake comparison is possible.

If the type is unclear, name it before proceeding. A misclassified type poisons every step
downstream.

### Question 2 — Staffed or absent territory?

Does the incoming material address a problem domain already staffed by an installed skill, or
a domain that is genuinely absent from the ecosystem?

This is the fork that determines the entire processing path:

- **Staffed territory** → fuse-delta runs in Mode A. Three passes, contradiction detection, fork
  resolution. The incoming material is a peer of something installed; the question is what it adds
  and where it contradicts.
- **Absent territory** → no merge runs at all. There is nothing to fuse against. The question
  collapses to: adopt as-is, adapt-and-install (re-author to your voice and ecosystem), or discard.
  Most external skills addressing absent territory should be adapted, not adopted raw — the friend's
  skill carries the friend's lineage, naming, and assumptions, which rarely transfer whole.

The diagnostic: search the installed ecosystem for any skill whose trigger condition would fire on
the same situation. If one exists, the territory is staffed. If none does, it is absent.

### Question 3 — Single function or multi-function?

If the incoming material spans more than one functional territory, decompose it before any
comparison. Run each component back through Questions 1 and 2 separately.

This is the step most often skipped, and skipping it is what imports regression. A multi-function
skill almost never maps cleanly onto a single installed skill. Some of its functions duplicate
installed organs — and at lower fidelity, because they were built for a different ecosystem. Some
address absent territory. Installing the whole object because one of its functions is genuinely
new drags the duplicated functions in alongside the valuable limb.

The rule: **the unit of intake is the function, not the document.** Decompose, then process each
function on its own verdict:

- Function duplicates an installed organ at equal or lower fidelity → discard. Do not merge.
- Function duplicates an installed organ but adds genuine constraint density → Complementary
  Delta into the existing skill via fuse-delta.
- Function addresses absent territory → extract as a candidate new organ; adapt-and-install.

---

## The Verdict

The three questions resolve to one of four processing paths, named explicitly before any further
work:

```
PATH A — Mode A Fusion
  Staffed territory, single function, genuine peer.
  → Hand to fuse-delta. Three passes. Resolve forks.

PATH B — Adapt and Install
  Absent territory, no installed analog.
  → Re-author to your voice and ecosystem. Forge as new skill. Place via /place.

PATH C — Decompose First
  Multi-function input.
  → Split into functions. Each function re-enters intake on its own. The document
    is never processed as one object.

PATH D — Discard
  Duplicates an installed organ at equal or lower fidelity, adds no density.
  → Note what was considered and why it was declined. Do not install. Do not merge.
```

The verdict is stated before the work begins, with reasoning — never run silently. This is the
fork-presentation mandate applied to intake itself: surface the chosen path and why it is
structurally correct in the same gesture, and let the conscious choice remain.

---

## Relationship to Fuse-Delta

Intake is upstream. Fuse-delta is one of the four paths intake can route to — Path A only.

Fuse-delta assumes a comparison surface and a peer relationship. Intake establishes whether that
assumption holds before fuse-delta is permitted to run. The two skills are sequential, not
overlapping: intake orients, fuse-delta merges. Running fuse-delta without intake is what produced
the live, slow orientation work this gate exists to eliminate — the session spent discovering,
mid-merge, that the incoming material wasn't a peer at all.

When intake routes to Path A, it hands fuse-delta the mode already determined and the specific
functions already isolated. Fuse-delta no longer has to discover its own targets; it receives them.

---

## Relationship to Placement Protocol

Intake and placement-protocol bracket the lifecycle of an external skill. Intake is the entry
gate — how does this come in. Placement is the location gate — once it is in and forged, where
does it sit in the architecture and what does it staff.

Anything intake routes to Path B or extracts via Path C as a new organ must then pass through
`/place` to earn its registry entry and arc-phase. Intake decides *whether and how* something
enters; placement decides *where* it lands. Neither substitutes for the other.

---

## Invocation Behavior

When `/intake` is invoked, Claude:

1. Reads the incoming material fully before any classification.
2. Answers Question 1 — names the material type. If unclear, surfaces the ambiguity and resolves it.
3. Answers Question 2 — searches the installed ecosystem for a trigger that would fire on the same
   situation, and declares the territory staffed or absent.
4. Answers Question 3 — if multi-function, decomposes and recurses each function through 1 and 2.
5. States the verdict — one of the four paths — with structural reasoning, in the same response.
6. On assent, executes the path: hands to fuse-delta, adapts-and-installs, decomposes, or discards.

The whole gate is meant to take two minutes. Its purpose is not depth — it is orientation. Depth
belongs to the path it routes to.

---

## What Intake Is Not

Not a merge tool — that is fuse-delta. Not a placement tool — that is placement-protocol. Not a
forge — that is spinal-column and intuition-forge. Not an extractor — that is the friction extractor.

Intake is the threshold. It owns one decision and one only: how should this incoming thing be
processed at all. It makes that decision fast and explicit, and then it hands off. Its entire value
is in being run *first* — before the instinct to drop the file in and start fusing has a chance to
turn the orientation work into a slow, live negotiation inside the session.

The friend will share again. This is the gate that meets every arrival the same clean way.
