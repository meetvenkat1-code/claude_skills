---
name: moult
description: >
  The organ of subtraction in a skill ecosystem that otherwise only knows how to add.
  Audits the Skill Registry against the actual installed skill files and against managed
  memory, surfaces every divergence between the three surfaces — phantoms, orphan installs,
  dead doctrine, never-fired skills — and reconciles them by writing corrected verdicts back
  into the registry. The inverse twin of placement-protocol: placement stamps each skill's
  BIRTH into the registry; moult stamps each DEATH with equal ceremony. Invoke with /moult
  to run a full reconciliation sweep, or /moult --check for a diagnose-only dry run that
  writes nothing. Trigger also on phrases like "audit the registry", "reconcile the skills",
  "what's drifted", "check for phantom skills", "the registry feels stale", "moult the
  ecosystem", "prune dead skills". Do NOT trigger automatically — moult is destructive-capable
  and runs only on intentional invocation.
triggers:
  - /moult
  - /moult --check
  - audit the registry
  - reconcile the skills
  - what has drifted
  - check for phantom skills
  - the registry feels stale
  - moult the ecosystem
  - prune dead skills
scope: global
version: 1.0
date: 2026-06-20
author: meet.venkat1@gmail.com
---

# moult

> The organ of subtraction. A system that can only add does not stay accurate — it decays
> into a mostly-accurate list, the most dangerous kind, trusted without checking. Moult is
> the one skill whose office is forgetting, deprecating, retiring, reconciling. Where every
> other skill in the ecosystem thickens or proliferates, moult sheds. It is placement-protocol
> read backwards: placement is the gate that installs and stamps each birth into the registry;
> moult is the gate that audits and stamps each death. Gate and ledger are one mechanism — in
> both directions.

---

## 0. WHEN MOULT FIRES

Moult never runs on its own. It is destructive-capable, and an auditor that fires
automatically is an auditor you stop trusting. It runs only when invoked:

- `/moult` — full reconciliation sweep, ending in a registry write you ratify.
- `/moult --check` — diagnose-only dry run. Produces the full reckoning, writes **nothing**.
  Use this to see the drift before committing to the cut.

The cadence moult is built for: run it when the ecosystem *feels* stale, when a build
references a skill that should exist and doesn't, after a long stretch of additive sessions,
or as the subtractive bookend to any season of heavy forging. Pair it with placement-protocol
the way intent-lock pairs with plumbline — placement is how skills enter, moult is how they
leave. An ecosystem that runs placement and never runs moult is one that can only inhale.

---

## 1. THE THREE SURFACES

Drift is not a property of any single record. Each surface is internally coherent — that is
exactly why drift hides. The registry believes itself. Memory believes itself. The filesystem
simply *is*. Drift becomes visible only in the **gap between** them, which means an auditor
that reads one surface is structurally blind to the only thing it exists to catch.

Moult's first act is to lay all three side by side:

| Surface | What it holds | What it can lie about |
|---|---|---|
| **REGISTRY** (`skill-registry.md` in Drive) | What you *declared* — the intended ecosystem | Can claim a skill that was never built, or a placement reality has moved past |
| **INSTALLED FILES** (the actual skill surface) | What *actually loads and fires* | Cannot lie — a file either exists or it does not |
| **MEMORY** (managed edits) | What you *believe* is true | Can assert doctrine the files have already abandoned |

### Ground truth: the filesystem

When the three disagree, **the installed filesystem wins.** A skill either has a file that
loads or it does not — that is the one surface that cannot hold an aspiration or a stale
belief. The registry holds what you *meant* to install; memory holds what you *think* is
true; the filesystem holds what *actually fires*. Registry and memory get corrected **toward**
the filesystem, never the reverse.

> Proof already in the ecosystem: registry and memory agree that intent-lock and plumbline
> are installed as the paired Opening/Closing bookends — a two-against-one consensus. Both are
> wrong. The filesystem, the lone dissenter, is the only surface that cannot wish a skill into
> being. Consensus between two surfaces that can both hold beliefs is not truth; it is shared
> aspiration. Moult trusts the one surface that cannot aspire.

---

## 2. THE DIVERGENCE CATEGORIES

Moult walks the three surfaces and classifies every disagreement into one of these:

- **PHANTOM** — registry (and/or memory) claims a skill the filesystem lacks. The most
  dangerous category: a phantom is a placement reality does not honor. (e.g. intent-lock,
  plumbline declared installed, no file present.)
- **ORPHAN INSTALL** — a file exists on the skill surface the registry never recorded. The
  ecosystem grew without the ledger noticing.
- **DEAD DOCTRINE** — memory asserts a constraint the files have moved past. (e.g. typography
  still carrying the Syne descender fix for a font already deprecated and gone.)
- **NEVER-FIRED** — a skill exists and is recorded but has never once triggered across the
  session history available. Not necessarily dead — may be dormant-but-load-bearing (rupture
  can go many sessions without firing yet is critical when it does) — but flagged for a verdict.
- **CONTRADICTION** — two surfaces (or two entries within one) assert incompatible things
  about the same skill: scheme, arc-phase, trigger, or staffed/orphan status.

---

## 3. THE VERDICT SET

Every flagged entry receives exactly one of four verdicts:

- **KEEP** — the divergence is benign or the flagged skill is dormant-but-load-bearing.
  No change; the reasoning is recorded so the next moult doesn't re-litigate it.
- **REPAIR** — the entry exists but is wrong. Correct it toward the filesystem (fix the
  placement, update the doctrine, reconcile the contradiction). The skill stays; the record
  is amended.
- **SHED** — the entry is a phantom, dead doctrine, or a confirmed-dead skill. Move it to
  the graveyard (§4). Never struck.
- **UNVERIFIABLE** — the filesystem could not be fully read this session, so absence cannot
  be confirmed. **No destructive action.** The entry is flagged for the next sweep when the
  surface is fully visible. This abstention is mandatory: moult never sheds on incomplete
  sight. A skill that exists but wasn't in view must never be cut for being unseen.

---

## 4. THE GRAVEYARD — SUBTRACTION WITH MEMORY

Moult is the organ of subtraction in a system whose entire pathology is *forgetting what it
did*. A moult that hard-deleted would cure drift by introducing a worse blindness: it would
erase its own decisions, leaving you unable to audit the auditor. Fatal for the one skill
whose authority comes from being trustworthy about subtraction.

So nothing is ever struck. Shedding is a **move-and-stamp**:

1. The entry is marked `status: shed`.
2. It is stamped with `shed_date` and `shed_reason` (the divergence category + the structural
   argument for the cut).
3. It is relocated to a `## GRAVEYARD` zone in the registry.

The living ledger stays as clean as a hard-delete would leave it — because the phase-map
projection **never renders the graveyard.** But the act of subtraction leaves a scar you can
read. You can always answer: *why did moult shed this, when, and was I right?* Every cut is
reversible — a shed entry can be exhumed back to living status if it turns out to have been
dormant rather than dead.

This is the exact inverse of placement-protocol, which stamps each birth into the registry.
Moult stamps each death with equal ceremony.

---

## 5. THE RECKONING — HOW MOULT SPEAKS ITS VERDICTS

Moult does not interrogate you item by item (that turns the one ritual meant to *clear* the
ecosystem into the most exhausting thing you do, so you avoid running it, so the drift
accumulates — the skill defeats itself by being too conscientious to use). Nor does it write
silently (a subtraction-organ whose destructive writes are invisible is not trustworthy).

It delivers a **proposed reckoning, batch-ratified:**

1. Moult does the full three-surface walk **autonomously.**
2. It assigns every flagged entry a verdict **with its structural reasoning.**
3. It lays the whole thing before you as one batch — every phantom, orphan, dead-doctrine,
   never-fired, and contradiction, each with a proposed KEEP / REPAIR / SHED / UNVERIFIABLE
   and the argument for it.
4. You ratify in **one gesture** — a bare "go" ratifies the whole sweep (assent convention) —
   **or** you strike individual lines where you diverge.
5. Only on ratification does moult write: repairs amended into the living ledger, sheds
   moved-and-stamped into the graveyard, the phase-map projection regenerated from the
   corrected registry.

This embodies the delegation mandate exactly: moult does all the deciding, shows all the
reasoning, writes nothing until you assent, and a fast "go" ratifies the entire audit at
once. The graveyard is the safety net under a too-fast ratification — any cut you wave
through is stamped, reversible, recoverable, never lost.

---

## 6. THE RECKONING FORMAT

Moult outputs the reckoning as a structured table — never prose (same law as the registry:
structured ledger, never narrative).

```
MOULT RECKONING — <date>
Surfaces read: REGISTRY ✓ | FILES <✓/partial> | MEMORY ✓

| # | Skill / Entry | Divergence | Verdict | Reasoning |
|---|---------------|------------|---------|-----------|
| 1 | intent-lock   | PHANTOM    | SHED    | Registry+memory claim installed; no file on surface. Filesystem is ground truth. → graveyard, reason: phantom. |
| 2 | typography/Syne| DEAD DOCTRINE | REPAIR | Memory entry 15 carries Syne descender fix; Syne deprecated, Space Grotesk is replacement. Amend doctrine. |
| 3 | rupture       | NEVER-FIRED| KEEP    | Dormant-but-load-bearing; fires rarely, critical when it does. No cut. |
| ...|              |            |         |           |

RATIFY: "go" to commit all · or strike line numbers to override.
```

If `--check` was passed, the table is produced and the footer reads:
`DRY RUN — nothing written. Re-run /moult to commit.`

---

## 7. AFTER THE WRITE

On ratification and write, moult's final act mirrors placement-protocol's: **the
reconciliation IS the registry write.** Gate and ledger are one mechanism. Then:

- Regenerate the SVG phase-map projection **from** the corrected registry (never by hand,
  never holding a placement the registry lacks).
- If any SHED or REPAIR touched a constraint held in managed memory, surface the specific
  memory edits that now need updating — moult does not silently rewrite memory, it names what
  drifted and offers the correction for your ratification (the constitutional-override law:
  managed edits are canonical, so they change only by your hand).
- Report the net change: N repaired, N shed to graveyard, N unverifiable carried forward.

---

## 8. THE PAIRING

placement-protocol : moult :: intent-lock : plumbline :: inhale : exhale.

- **placement-protocol** — the gate every named friction passes through to ENTER. Stamps birth.
- **moult** — the gate every drifted entry passes through to LEAVE. Stamps death.

Run placement when something is born. Run moult when the ecosystem feels heavier than the
living skills justify. An ecosystem that runs only placement accumulates phantoms; one that
runs moult without mercy sheds the dormant. The verdict set's KEEP and UNVERIFIABLE are the
mercy; the graveyard is the memory; the filesystem is the truth.
