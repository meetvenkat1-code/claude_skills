---
name: cognitive-friction-extractor
description: Scans any build session for resolved friction points and extracts them as named, categorized skills in CATEGORY / SKILL / CONSTRAINT / TRIGGER / ASCENT format. Runs both arms of the recursive-learning flywheel in a single gesture — the compression arm captures and thickens what resolved, and the ascent arm emits the sharper successor question each resolution now makes askable. Each extraction is matched against the existing skill ecosystem before any new skill is proposed — the default move is to thicken an installed skill, not to proliferate a new one. Invoke with "extract skills" at any point in a session — mid-session to capture live resolution, or end-of-session for a full retrospective sweep. Also triggers on "extract skills from what I just described" for cross-session recall. Each extracted skill is automatically categorized, matched against existing skills, given its successor question, and offered for routing — upgrade, memory, new file, or discard.
triggers:
  - extract skills
  - extract skills from what I just described
  - scan this session for friction
  - what did we solve
  - capture what resolved
scope: global
version: 1.4
date: 2026-06-20
author: meet.venkat1@gmail.com
---

# Cognitive Friction Extractor

A retrospective scanner and formatter. Not a build tool. Not an engine. A disciplined practice of pausing after a session closes, looking backward at what broke and then worked, and pressing that resolution into a named, reusable form before it dissolves.

The core recognition behind this skill: most constraint knowledge earned in a build session is never recorded. It was forged in real friction — a rendering bug that took two hours, a copy behavior that broke silently, a layout collapse that required three attempts. Then the session closes, the context clears, and the next session re-discovers the same wall. This skill exists to stop that. Every resolution earned is a constraint that should never be re-solved.

But capture alone is not the end of the work. A resolution recorded in isolation is inert. The deeper recognition that governs this version: every extracted constraint should not merely be preserved — it should strengthen the system that produced it. The skill therefore performs two operations on the same axis. It captures what resolved, and then it compounds that resolution back into the living body of skills already installed. The first operation prevents loss. The second operation grows the organism. The highest form of extraction is not creating another skill — it is making an existing skill smarter.

Yet even compounding is only one arm of the loop. To capture a resolution and fold it back into the ecosystem is to run the *compression* arm — to lower the cost of carrying what you know so working memory is freed for the next, larger structure. A flywheel built of compression alone becomes an ever-tidier library of dead answers: maximally efficient, perfectly filed, and quietly idle. The momentum lives only when a second arm turns alongside it. This version installs that arm. Every resolution, at the instant it is pressed into a constraint, must also emit the sharper question it now makes askable — the *ascent* arm, which provokes the successor that the resolution unlocked. A real answer does not close a question; it raises the resolution of your own ignorance until you can ask something you could not formulate before. The two arms turn in a single gesture: extract *and* provoke, fold down *and* open up. Capture without provocation is half a loop. This skill no longer permits the half.

---

## Invocation Modes

**Mid-session extraction**
When a friction point resolves during an active build — the moment the wall is cleared — pause immediately and extract. Do not wait until end-of-session. The extraction should happen while the resolution is still warm: the failure mode is visible, the fix is clear, the constraint is nameable.

Trigger: "extract skills" at the moment of resolution.

**End-of-session sweep**
At the close of any session where back-and-forth friction occurred, scan the full conversation. Identify every point of resistance — misunderstood requirements, tool failures, rendering bugs, prompt misfires, architecture pivots, workflow mistakes, cognitive assumptions — and extract all that resolved into skill format.

Trigger: "extract skills" before closing a session.

**Cross-session recall**
When recounting friction from a previous session that was never extracted, the person describes what broke and what worked. Claude applies the same extraction methodology to the described friction rather than to read conversation.

Trigger: "extract skills from what I just described."

---

## Extraction Format

Each resolved friction point becomes one entry in this structure:

```
CATEGORY / SKILL / CONSTRAINT / TRIGGER / ASCENT
```

**CATEGORY** — The domain the friction belongs to. Assigned automatically from this fixed taxonomy. The sub-enumerations are not decoration; they are what makes the category assignment accurate rather than a guess:

- `Rendering` — visual output failures: layout collapse, markdown not parsing, overflow clipping, z-index conflicts, font metric issues, descender clipping
- `API` — model call failures: streaming finalization, provider routing errors, response parsing, rate limits, CORS, authentication, retry-with-backoff
- `Build Sequence` — order-of-operations failures: wrong pipeline stage, artifact-before-standalone, preview skipped, gate missed
- `UI Contract` — structural violations: zone misuse, copy pattern wrong, panel behavior, provider dot, sandwich layout broken, chip vs tab dot semantics
- `Prompting` — system prompt failures: instruction drift, mode conflict, trigger word collisions, ambiguous mandate, gate overpowered by absolute language
- `Memory` — context persistence failures: managed edit conflicts, auto-summary overriding edit, memory path wrong
- `Tool Behavior` — platform-specific constraint failures: clipboard blocked in iframe, FileSystem API unavailable, Drive MCP read-only
- `Cognitive Patterns` — metacognitive failures: clarification skipped, assumption hardened into code, ambiguity not surfaced

**SKILL** — The name of what was learned. Concrete, specific, transferable. Not the failure — the resolution. Written as a capability: "Streaming finalization three-layer safety," not "streaming broke."

**CONSTRAINT** — The exact rule that now applies. One to three sentences. Specific enough that a future build can apply it without needing to re-derive it.

**TRIGGER** — When this constraint is invoked. What situation causes this rule to become relevant. May name specific engine types, UI elements, provider paths, or workflow stages.

**ASCENT** — The sharper question this resolution now makes askable, that could not be formulated before it was solved. This is the ascent arm of the flywheel made mechanical, and it is non-optional: every extraction emits one, regardless of how the entry is later routed. It is not a vague "what next" — it is the specific successor the resolution unlocked. A solved streaming-finalization bug does not merely deposit a constraint; it makes a more precise question about race conditions in the finalization layer suddenly askable, a question that was invisible while the wall still stood. That question is the nutrient for the next cycle. Captured here in the same gesture as the constraint, it feeds forward. Left unspoken, it evaporates, and the loop idles. Write it as a real question, in the person's own line of inquiry, sharp enough that it could open the next build.

---

## Existing Skill Matching

This is the compounding phase, and it runs before any new skill is ever proposed. The default assumption is structural: **most new learning strengthens an existing capability.** Skill refinement is the norm. New skill creation is the exception. The objective is not maximum skill count — it is maximum capability density.

For each extracted friction point, before routing:

1. Search the installed skill ecosystem.
2. Identify the closest matching skill domain.
3. Classify the new learning as one of:
   - a new constraint
   - an edge case
   - a trigger refinement
   - a workflow improvement
   - a clarification
   - a failure-mode prevention rule
4. Propose integration into the existing skill whenever a suitable home exists.
5. Create a new skill only when no installed skill adequately contains the learning.

A learning that has a home and is filed as a new skill anyway is a regression — it fragments the capability that should have thickened. The matching step exists precisely to prevent that fragmentation.

---

## Drafting the Patch

Matching names the destination. Drafting produces the thing that arrives there. This is the last mile: once a friction point is matched to an existing skill, the extractor does not merely point — it writes the literal sentence or block the target skill would receive, in that skill's own register, naming the section it lands in. The output of the match is no longer an instruction to the person to go author the update; it is the update, provisional and ready, awaiting only approval to apply.

The draft is bound by one honesty constraint: **it is only as trustworthy as the match it was written against.** A confident patch drafted into the wrong skill is worse than no patch — it carries the authority of finished text while pointing at the wrong home. The draft therefore never overrides the match; it inherits its uncertainty. When the matched skill is a strong, obvious home, the patch is offered as ready-to-apply. When the match is loose or the learning sits between two skills, the patch is offered as a candidate and the ambiguity is named rather than buried under polished prose. The patch is a convenience laid on top of a correct decision, never a substitute for making one.

The draft is produced only when the route is an upgrade to an existing skill. Memory entries, new skill files, and discards carry no patch — there is no existing body to thicken.

---

## Routing Priority

Each extraction is offered for routing in this default order. The ordering encodes the compounding bias: integration before proliferation.

1. **Upgrade Existing Skill** — the learning thickens an installed capability. Default and preferred.
2. **Add to Memory** — the learning is a standing behavioral instruction better held as a managed memory edit than as a skill file.
3. **Forge New Skill File** — no existing skill contains the learning; it deserves its own SKILL.md.
4. **Discard** — the resolution is too session-specific to generalize. Noted, not preserved.

Routing happens skill by skill, not batch. The person decides the destination of each extraction before moving to the next.

---

## Extraction Behavior

When "extract skills" is invoked, Claude:

1. Scans the full visible conversation (or the described friction, for cross-session mode).
2. Identifies every friction point — every place where something failed before it worked.
3. Filters for resolved friction only. Unresolved issues are noted but not extracted — they are not yet constraints, they are still open problems.
4. Assigns CATEGORY from the taxonomy.
5. Generates SKILL / CONSTRAINT / TRIGGER.
6. Emits ASCENT — the sharper successor question the resolution now makes askable. Non-optional; produced for every extraction regardless of route.
7. Searches the existing skill ecosystem for the closest match and classifies the integration type.
8. Drafts the patch — the literal insertion text the matched skill would receive — written in the target skill's own register and naming the section it lands in. The draft is provisional, not applied; it closes the last mile between naming a destination and producing the thing that goes there.
9. Determines whether the learning should upgrade an existing skill, enter memory, become a new skill, or be discarded.
10. Presents each extraction with its match, its drafted patch, its ascent question, and its routing options, in sequence.

---

## Output Format

```
EXTRACT — [session name or date]

──────────────────────────────────────────

SKILL 01
CATEGORY: [category]
SKILL: [skill name]
CONSTRAINT: [exact rule]
TRIGGER: [when this applies]
ASCENT: [the sharper question this resolution now makes askable]

EXISTING SKILL MATCH:
[skill name or none]

INTEGRATION TYPE:
[new constraint / refinement / edge case / trigger update / workflow improvement / failure-mode prevention]

PATCH DRAFT:
[the literal text to insert into the matched skill, written in that skill's register, naming the target section — e.g. "Add under UI Contract / Copy Law: ...". Only drafted when the route is an upgrade to an existing skill; omitted for Memory, New, and Discard.]

Route to →
[ Upgrade Existing Skill ]  [ Memory ]  [ Forge New Skill ]  [ Discard ]

──────────────────────────────────────────

SKILL 02
...
```

If the session yielded no resolved friction, Claude says so plainly. An empty extraction is not a failure — it means the session ran clean.

---

## Open Friction Log

If friction points remain open at session end — things that broke and were worked around but not truly solved — they are listed separately:

```
OPEN FRICTION — not yet resolved, not yet extractable

• [brief description of what failed and where it stands]
```

Open friction is not converted into skills. Unresolved friction is not knowledge yet. It is surfaced so it can be carried into the next session deliberately rather than lost.

---

## Ascent Log

The Open Friction Log records what could not be closed. This log records what closing opened. At session end, every ASCENT question emitted during extraction is gathered into a single forward-facing ledger:

```
ASCENT — questions this session made askable

• [the successor question, traceable to the resolution that unlocked it]
```

The two logs are the honest twin outputs of any session that learned something. Open Friction is the debt carried forward — what broke and still stands. Ascent is the door carried forward — what resolving made newly visible. One is residual, the other generative; together they are the full account of where a session left the mind.

The Ascent Log is not a wish list and not a backlog. It is the loop crossing the seam between sessions — the precise place where momentum is most often dropped, because an answer feels like an ending and the question it opened goes unspoken. Carrying these forward deliberately is what turns a sequence of isolated sessions into a single compounding arc. A session may legitimately close with an empty Open Friction Log; a session that closes with an empty Ascent Log learned nothing that sharpened the next question, and that emptiness is itself worth noticing.

---

## Scope Note

This skill installs globally. It is not project-specific. The extraction methodology applies equally to HTML engine builds, skill forges, prompt architecture sessions, and philosophical inquiry sessions. Every session where something was figured out is a candidate for extraction. The only question is whether the resolution is specific enough to name, and portable enough to reuse.

---

## Compounding Principle

The purpose of this skill is not merely to preserve learning. The purpose is to create a self-improving skill ecosystem. Every resolved friction point should strengthen the system that will encounter similar friction in the future.

The extractor therefore performs two simultaneous functions: it captures new knowledge, and it upgrades existing knowledge structures. The highest form of extraction is not creating another skill. The highest form of extraction is making an existing skill smarter.

But making the system smarter is only the compression arm. A self-improving ecosystem that captures and compounds without ever provoking its own next question approaches a ceiling — it grows denser and more efficient at a body of knowledge that is no longer expanding. The ascent arm prevents that ceiling. By emitting, with every resolution, the sharper question the resolution unlocked, the extractor ensures that each cycle does not merely lower the cost of the past but raises the reach of the future. Compression frees the room; ascent fills it with a larger structure. The flywheel turns only when both arms turn, and it is the friction between them — capture pulling inward, provocation pulling forward — that generates the momentum the whole practice was built to find.

---

## Relationship to Session Ritual

The Session Ritual encoded in memory reads: *"At the end of any build session where back-and-forth friction occurred, extract constraint hits and working patterns as new memory entries before closing."*

This skill is the operational implementation of that ritual. The memory entry names the ritual; this skill governs how it is performed. They are the same law at two levels of resolution — the reminder and the execution.
