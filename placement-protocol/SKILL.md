---
name: placement-protocol
description: The deliberate gate every named friction passes through after it is extracted and before it is installed as a skill. Resolves the four structural questions — organizing scheme, arc-phase, trigger condition, staffed-or-orphan verdict — and writes the result to the Skill Registry, the single structured source of truth for the ecosystem. Runs socratic by default (questioning the person through each placement to train structural instinct) with an autonomous escape hatch. The complement of cognitive-friction-extractor — the extractor NAMES the friction, this skill PLACES it. Invoke with /place to smelt a batch of named-but-unplaced frictions, and /map to regenerate the SVG zone projection from the registry on demand.
triggers:
  - /place
  - place these skills
  - place this friction
  - run placement
  - locate this in the architecture
  - where does this skill belong
  - /map
  - regenerate the skill map
  - project the zone map
scope: global
version: 1.0
date: 2026-06-19
author: meet.venkat1@gmail.com
---

# Placement Protocol

A deliberate gate. Not a scanner, not a builder, not an engine. The cold, slow act of taking a friction that has already been named and locating it precisely in the architecture before it is allowed to become a skill.

The core recognition behind this skill: naming a friction and placing it are two different cognitive acts running at two different temperatures, and the ecosystem has only ever had the first. `cognitive-friction-extractor` scans a session, finds what resolved, and presses it into a named form — CATEGORY / SKILL / CONSTRAINT / TRIGGER. But naming is not locating. A named skill with no declared organizing scheme, no arc-phase, no staffed-or-orphan verdict enters the ecosystem as an orphan — a peer on a flat list. Enough orphans and the ecosystem degrades into exactly what it was before any of this: nine things you must hold in working memory at once, asking "which one now?" of each. The flat list is the disease. This skill is the gate that prevents it from ever forming.

The deeper recognition that governs this skill: the gate and the ledger are one mechanism. Placement that does not write to a durable record is inert — it resolves the structure in the moment and then dissolves with the session, and the next placement re-derives the same map from scratch. So the protocol's final act on each friction is not a recommendation to the person to go update something. It is the atomic write to the Skill Registry itself. To place is to record. Nothing enters the ecosystem without passing the gate, because the gate *is* how things enter the record. The moment one skill gets installed by hand without an entry, the registry stops being the source of truth and becomes a mostly-accurate list — which is the most dangerous kind, trusted without checking.

---

## The Two Acts and Their Temperatures

Catching friction is hot and fast. It happens mid-build, while the wall is still warm, the failure visible, the fix clear. That is the extractor's domain.

Placing friction is cold and deliberative. It asks structural questions that deserve consideration, not reflex. Fusing placement to the tail of extraction would force the slow act to run at the speed of the fast one — and placements made in haste are precisely how orphans slip through.

So placement is held back as its own pass. The extractor scatters named-but-unplaced frictions through a session like ore. `/place` is the smelting pass that takes the whole batch at once and locates each piece in the structure. Batch placement carries a quiet advantage that one-at-a-time placement hides: when several frictions are placed against each other, the relational structure becomes visible. Two that seemed separate reveal themselves as one skill. Three crowd a single phase while another phase stands undefended. Placement-in-batch surfaces what placement-in-isolation cannot.

---

## The Family Above the Four Questions

Before the questions, the frame they descend from. The parent dimension is **organizing schemes** — the family of ways a set of things can be related. It has three children, and conflating them is the original sin of skill organization because they look identical on the page.

- **Pipeline** — organizes by *dependency*. The arrows mean "feeds into." Order is truth. Reorder two stages and the whole thing breaks. (`spinal-column → intuition-forge` is a true pipeline: the spine must exist before the engine forms around it.)
- **Lifecycle / phase model** — organizes by *temporal stage*. The groupings mean "belongs to the same season." Membership is loose; many things can happen within a phase in any order. Reordering is fine, but things still cluster into befores and afters. (The whole engine-build arc is a lifecycle: Opening → Forging → Governing → Compressing → Closing → Harvesting.)
- **Taxonomy** — organizes by *shared essence*. The groupings mean "same nature," regardless of when or whether anything runs. No temporality at all. (Biology's kingdoms.)

The governing insight: **the right scheme depends on the recurring decision being made of the set, not on the set itself.** The same skills can be validly organized more than one way. The phase model wins when the recurring question is "which one now?" — because phase is the dimension that prunes that question fastest. If the recurring question were instead "which of these can run without an engine present?", a taxonomy by dependency would win. Do not seek the one true classification. Seek the classification fitted to the decision you keep having to make.

Most real practices are **lifecycles containing small embedded pipelines** — a loose phase model as the outer container, with tight ordered pipelines load-bearing inside individual phases. The engine-build ecosystem is exactly this. When placing, expect this nested form as the default, not the exception.

---

## The Four Questions

Each friction, once named, is placed by resolving these four — in order. They are the gate.

**Question 1 — Which organizing scheme governs it?**
Pipeline, lifecycle/phase, or taxonomy. Use the diagnostic: if reordering two stages breaks the whole, it is a pipeline. If reordering is fine but things cluster into befores and afters, it is a lifecycle. If there is no temporality at all, it is a taxonomy. Most placements resolve to: a phase within the lifecycle, or a stage within an embedded pipeline.

**Question 2 — Which arc-phase does it staff?**
Name the phase of the relevant lifecycle this skill defends — Opening, Forging, Governing, Compressing, Descending, Closing, Harvesting, or a phase named fresh for a new domain. If the skill belongs to an embedded pipeline, name both the phase and its position in the pipeline.

**Question 3 — What is its trigger condition?**
The exact situation that wakes this skill. Not a paraphrase of what it does — the condition under which a future self reaches for it. Specific enough to fire reliably and not collide with a neighbor's trigger.

**Question 4 — Staffed or orphan?**
Does this thicken a skill that already exists, or does it stand alone? If it thickens, name the skill it joins — and prefer thickening, exactly as the extractor prefers it; capability density over skill count. If it stands alone, name the phase it newly defends, and check the whole arc: is any phase now left undefended? An empty phase is an exposed flank and a build target. This question is where the placement protocol becomes generative — it does not only file what exists, it reveals what is missing.

---

## Registry Architecture

Separate the master record from its projection. This is the same law as the dual-pipeline build convention: standalone source first, artifact by projection, never artifact-first. The truth is durable; the picture is disposable.

**The Skill Registry is the single source of truth.** It is *structured* — a table or YAML block, never prose. Prose cannot be queried, cannot be projected, and slowly becomes another thing that must be read rather than consulted. Each entry carries exactly the fields the four questions produce:

```yaml
- skill: <name>
  scheme: pipeline | lifecycle | taxonomy
  phase: <arc-phase staffed>
  pipeline_position: <name + position, if inside an embedded pipeline; else null>
  trigger: <the condition that wakes it>
  verdict: staffed | orphan
  thickens: <skill it joins, or null if standalone>
  defends_phase: <phase newly defended, if standalone; else null>
```

**The SVG zone map is demoted to a projection.** It is a view *of* the registry, regenerated *from* it on demand — never maintained by hand, never holding a placement the registry lacks. Binding map-regeneration to every registry write would make the cheap act expensive and tempt the person to skip placements to avoid the cost. So the two are split: the ledger updates always and atomically; the picture updates only when asked for, via `/map`.

---

## Invocation Modes

**Socratic placement — default.**
`/place` walks the person through the four questions as prompts, one friction at a time. The person answers; the placement is something arrived at, not received. This is slower, and the slowness is the point: each pass through the four questions trains the person's own structural instinct, so the protocol is engineered to make itself progressively less necessary. The correct asymmetry for a practice built on recursive compounding learning — a tool whose job is to leave behind not just a registry but a placed mind, one that sees scheme, phase, and trigger on sight. The slowness is not a cost. It is the tuition.

**Autonomous placement — escape hatch.**
At any point the person may say "you place it" and the protocol switches to autonomous for that entry: it reads the named friction, resolves all four questions itself, writes the registry entry, and presents the finished placement for audit. Use this when the instinct is already built and throughput matters more than training — the tuition already paid.

The default is socratic *because the default is what shapes you*. The escape hatch exists for when you have outgrown the need.

**Map projection.**
`/map` regenerates the SVG zone map from the current registry state. A separate deliberate act, never bolted to the write. Invoke it when you want to *see* the whole ecosystem, scan for undefended phases, or share the architecture.

---

## Placement Behavior

When `/place` is invoked, Claude:

1. Gathers the named-but-unplaced frictions — from the current session's extractions, or from what the person names.
2. Confirms the batch before smelting, so the person sees the whole set placed against each other.
3. For each friction, in socratic mode, walks the four questions as prompts and waits for each answer before the next — surfacing a recommendation with structural reasoning alongside every question, never presenting the fork bare. In autonomous mode (on "you place it"), resolves all four itself and presents the result for audit.
4. After resolving the four questions for a friction, performs the atomic registry write — appending or updating the structured entry. The write is the placement's final act; there is no placement that does not record.
5. Flags any phase the batch leaves undefended, naming it as a build target.
6. Moves to the next friction only when the current one is placed and written.
7. **Placement Echo (Ligament 3 — Ecosystem Integration):** After the full batch is placed and written, ask one question before closing: does any new placement expose a gap in a currently installed governing skill — ui-contract, typography, prompt-engine-interface-contract — that should be patched now? If yes, generate the candidate upgrade text and mark it as ready for fuse-delta absorption. If no, state "No governing skill upgrades triggered." The harvest is not complete until the ecosystem has been asked whether it needs to change in response to what was just placed.

When `/map` is invoked, Claude regenerates the SVG zone projection from the current registry — never from memory, never holding what the registry does not.

---

## Output Format

```
PLACE — [session name or date]

BATCH: [n frictions named, awaiting placement]
──────────────────────────────────────────

FRICTION 01 — [name]

  Q1 SCHEME:    [pipeline / lifecycle / taxonomy]  ← recommendation + reasoning
  Q2 PHASE:     [arc-phase staffed]
  Q3 TRIGGER:   [the condition that wakes it]
  Q4 VERDICT:   [staffed → thickens <skill> | orphan → defends <phase>]

  REGISTRY WRITE:
  - skill: ...
    scheme: ...
    phase: ...
    pipeline_position: ...
    trigger: ...
    verdict: ...
    thickens: ...
    defends_phase: ...

  ✎ written to registry.

──────────────────────────────────────────

FRICTION 02 — ...

──────────────────────────────────────────

UNDEFENDED PHASES (build targets):
• [phase with no defender, if any]
```

If the batch is empty — nothing named and unplaced — Claude says so plainly. An empty batch is not a failure; it means every extracted friction already found its home.

---

## Relationship to the Extractor

These two skills are a true inner pipeline, and the order is load-bearing: extraction must precede placement, because you cannot place what is not yet named.

- `cognitive-friction-extractor` NAMES — it scans, categorizes by domain, and produces CATEGORY / SKILL / CONSTRAINT / TRIGGER. It catches the ore.
- `placement-protocol` PLACES — it resolves scheme, phase, trigger, and staffed-or-orphan, and writes the registry. It smelts the ore and files the metal.

The extractor's routing step ("Upgrade / Memory / Forge New / Discard") answers *what kind of destination*. The placement protocol answers *where exactly in the structure*, and makes that answer durable. The extractor's "Forge New Skill" route is the precise handoff point: a new skill named by the extractor must pass through `/place` before it is considered installed. A new skill that skips the gate is an orphan by definition.

---

## Scope Note

This skill installs globally. The placement methodology is domain-agnostic — it applies to any ecosystem of skills, frameworks, or modules where the recurring question is "which one now?" To build a placement structure for a new goal-domain: name the domain's natural arc as a sequence of phases first (never start from the tools — start from the arc), sort existing tools into phases by function not feature, find the embedded pipelines inside individual phases, then scan for undefended phases as build targets, and finally name the bookends — the opening that sets the axis and the closing that proves it held — because a goal with no defined entry and no proof-of-completion leaks at both ends.

---

## Governing Principle

The purpose of this skill is not to file skills neatly. The purpose is to keep the ecosystem inspectable as a single coherent architecture rather than letting it decay into a flat list of peers.

Every placement does two things at once: it locates one skill in the structure, and it keeps the registry — the one durable map of the whole — true. The gate and the ledger are one mechanism precisely so that the act of placing and the act of recording can never drift apart. The highest form of placement is not filing the skill in front of you. It is the moment the gate reveals a phase no skill yet defends — because that is the protocol telling you what to build next.
