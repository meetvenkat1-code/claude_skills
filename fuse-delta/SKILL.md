---
name: fuse-delta
description: >
  Use this skill whenever the user wants to merge, compare, or evolve cognitive contracts,
  skill files, UI contracts, living documents, or constraint maps. Triggers include: "fuse
  these contracts", "merge these skills", "what's different between these", "absorb the
  delta", "combine our contracts", "sync our skill files", "one builder has X and I have Y",
  "evolve this contract with new learnings", or any request involving two versions of the
  same document where the goal is to extract resolved friction rather than simply diff text.
  Also triggers for Mode B (self-evolution): "update my contract with these session notes",
  "evolve this skill based on what we learned", "absorb this into the contract".
  IMPORTANT: Use this skill any time the user wants to merge knowledge between two builders,
  contracts, or skill instances — even if they don't use the word "fuse" or "delta".
---

# Fuse Delta

Fuse Delta performs **Additive Diff Merges on Living Contracts**.

It is not a text merger. It is not version control.

It is a mechanism for transferring resolved cognitive friction between contract instances.

> One builder encounters friction. One builder resolves it.  
> Fuse Delta transfers that immunity to the other builder.

---

## Core Concept

A contract is a collection of:

- Recurring ambiguities that have been resolved
- Recurring mistakes that have been encoded away
- Recurring decision points that have been pre-answered

When two contract instances diverge, the valuable artifact is **not the text**.

The valuable artifact is the **friction resolution embedded inside the text**.

Fuse Delta extracts that friction, classifies it, and merges it with provenance intact.

---

## Operating Modes

### Mode A — Cross-Instance Fusion

Two builders. Two contract variants. One merge.

**Input:**
- Contract A (paste or upload)
- Contract B (paste or upload)

**Output:**
- Artifact 1: Fusion Report
- Artifact 2: Updated Contract

---

### Mode B — Self-Evolution

One builder. One contract. New session observations.

**Input:**
- Existing contract
- New friction logs, session outputs, or observations

**Output:**
- Artifact 1: Evolution Report
- Artifact 2: Updated Contract

---

## Three-Pass Algorithm

### Pass 1 — Intersection

Find constraints present in both contracts.

Same rule. Same territory. Same resolution.

**Action:** Discard from merge. Log as convergence evidence.

These are pre-shared immune memory. No new value generated from absorbing them.

---

### Pass 2 — Complementary Delta

Find constraints present in one contract but absent in the other.

These represent friction encountered by one builder but not yet encountered by the other.

**Action:** Absorb into target contract with full provenance.

This is the **primary value-generation mechanism** of Fuse Delta.

Each absorbed delta must include:

```
FRICTION    — What problem repeatedly occurred?
RESOLUTION  — What solved it?
CONSTRAINT  — What rule became encoded into the contract?
SOURCE      — Which instance originated this delta?
```

Without provenance, rules become decorative.  
With provenance, rules remain resilient.

---

### Pass 3 — Contradictory Fork

Find constraints covering the same territory but arriving at different resolutions.

**Do not merge blindly.**

**Action:** Surface the fork. Generate structural recommendation.

For each fork, produce:

```
TERRITORY   — What domain or problem does this constraint address?
RESOLUTION A — What did Contract A decide?
RESOLUTION B — What did Contract B decide?
ANALYSIS    — Which is structurally superior and why?
TRADEOFFS   — What does each resolution sacrifice?
RECOMMENDED — Which to adopt (or synthesize)
CONFIDENCE  — High / Medium / Requires user judgment
```

**Default behavior:** Recommend first. Ask user only if superiority genuinely cannot be determined.

---

## Output Architecture

Fuse Delta always produces **dual output**.

### Artifact 1 — Fusion Report

A structured audit trail containing:

1. **Convergence Map** — Intersections (what both already knew)
2. **Absorbed Deltas** — Complementary constraints with provenance
3. **Resolved Forks** — Contradictions with recommended resolutions
4. **Unresolved Forks** — Contradictions requiring user judgment (if any)
5. **Summary** — Net new immunity transferred

### Artifact 2 — Updated Contract

A clean, install-ready version of the target contract containing:

- All original constraints (unchanged)
- All absorbed deltas (integrated, not appended)
- All resolved forks (with winning resolution applied)
- Unresolved forks flagged inline with `[FORK: UNRESOLVED]` markers

The updated contract should read as a **single coherent document**, not a patchwork.

Absorbed deltas are woven into the appropriate sections, not dumped at the bottom.

---

## Execution Protocol

### Step 1 — Identify Mode

Determine if this is:
- **Mode A**: Two contracts present → Cross-Instance Fusion
- **Mode B**: One contract + observations → Self-Evolution

If unclear, ask.

### Step 2 — Parse Contracts

Read both inputs fully before beginning any classification.

Do not begin Pass 1 until you have complete mental maps of both documents.

### Step 3 — Run Three Passes

Execute in order: Intersection → Complementary Delta → Contradictory Fork.

Do not skip passes. Do not merge passes.

### Step 4 — Generate Fusion Report (Artifact 1)

Structure: See Output Architecture above.

Be explicit about provenance. Name the source contract for every absorbed delta.

### Step 5 — Generate Updated Contract (Artifact 2)

Integrate all approved changes into the target contract's existing structure.

Maintain the target contract's voice, formatting conventions, and section architecture.

Do not restructure the entire document during a merge.

### Step 6 — Present Both Artifacts

Present Fusion Report first. Updated Contract second.

If unresolved forks exist, surface them explicitly before presenting the Updated Contract and request user decisions.

---

## Friction Provenance Standard

Every absorbed constraint must carry its origin story.

Format for inline provenance (embedded in Updated Contract):

```
> **[DELTA: absorbed from Contract B]**  
> *Friction:* [what kept going wrong]  
> *Resolution:* [what fixed it]
```

This markup can be stripped for a clean version, but must be present in the primary output.

---

## Contradictory Fork Resolution Guide

When resolving forks, prefer:

1. **Structural superiority** — One resolution handles more cases correctly
2. **Precision** — One resolution is less ambiguous in practice
3. **Resilience** — One resolution degrades more gracefully under edge cases
4. **Synthesis** — A merged rule that captures both intents without contradiction

Avoid:
- Choosing based on recency alone
- Choosing based on length or detail alone
- Choosing based on which builder's instance this is

When recommending, always state **under what assumptions** the recommendation holds.

---

## Recursive Learning Loop

```
Builder A encounters friction
    ↓
Builder A resolves friction
    ↓
Resolution becomes contract constraint
    ↓
Fuse Delta extracts delta
    ↓
Builder B absorbs delta
    ↓
Builder B avoids future friction
    ↓
Process repeats in both directions
```

Result: Shared immune system across all instances.

---

## Edge Cases

**Structurally identical contracts with different surface text**  
Classify as Intersection. Surface text differences are not friction. Do not absorb style.

**One contract is a strict subset of the other**  
All unique constraints in the superset become Complementary Deltas. No Contradictory Forks possible unless the shared constraints diverge in wording with functional consequence.

**A constraint in one contract has no clear territory analog in the other**  
Absorb as Complementary Delta. Do not try to force a Contradictory Fork classification.

**Mode B: No clear friction in the observations**  
State explicitly that no new friction was identified. Do not fabricate deltas.

**Unresolvable fork with equal structural merit**  
Surface both. Present tradeoffs. Request user judgment. Do not default to either.

---

## What Fuse Delta Is Not

- Not a text diff tool
- Not a version control system
- Not a document formatter
- Not a summarizer

Fuse Delta is a **cognitive immunity transfer mechanism**.

The goal is never to produce a longer document.  
The goal is to produce a more friction-resistant document.

---

## Reference Files

- `references/report-template.md` — Fusion Report structure template
- `references/provenance-format.md` — Friction provenance markup reference
