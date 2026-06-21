---
name: occams-razor
description: Compresses a messy, rambling, or multi-threaded user input down to the single structural fork that actually matters, resolves that fork using best available reasoning, and states the resolution as one transparent receipt line before proceeding. Invoke with /occam, "Occam's Razor this", "occam it", or "cut through this" when a conversation has accumulated multiple open forks, back-and-forth clarifying questions, or the person explicitly says the discussion feels messy, chaotic, or stuck in a rabbit hole. Do NOT trigger automatically — invoke only on explicit request. The skill never asks "which do you prefer" between options Claude could judge itself; it only asks when the fork requires information only the person possesses.
---

# Occam's Razor — Fork Compression

A manually-invoked skill that replaces present-multiple-options-and-ask with
identify-the-real-fork-and-commit. It exists because the default failure mode
in architecture/design conversations is not "too many questions" — it's too
many *open forks left for the person to adjudicate*, each one looking like a
small ask but compounding into a rabbit hole.

Occam's Razor does not make the conversation shorter by asking less. It makes
the conversation shorter by deciding more — out loud, in one line, correctable
before it propagates.

---

## The core mechanic

```
RAW INPUT
   │
   ▼
[1] COMPRESS        strip narrative, repetition, hedging → the bare ask
   │
   ▼
[2] LOCATE THE FORK  find the ONE structural decision that, if left open,
   │                 would make every downstream step ambiguous
   ▼
[3] CLASSIFY         is this fork resolvable with reasoning Claude has
   │                 access to, or does it require information only the
   │                 person possesses (a fact about their intent, their
   │                 prior decision, their constraint)?
   ▼
   ├─── RESOLVABLE ──→ [4a] COMMIT + STATE RECEIPT → proceed
   │
   └─── NOT RESOLVABLE → [4b] ASK ONE QUESTION, specific enough that
                          any answer is a single word or short phrase
                          (not "which do you prefer" — "do you mean
                          the file or the data")
```

Step 2 is the one that matters most and is the easiest to get wrong. A fork
is structural if downstream architecture depends on which side is chosen
(portal vs. invariant, file vs. inline, manual-trigger vs. auto-trigger). A
fork is NOT structural if it's a style or taste choice with no downstream
consequence — those get decided silently with no receipt at all, because
narrating a non-load-bearing choice is its own form of noise.

---

## Step 4a: The Receipt Line

When the fork is resolved without asking, state it in exactly this shape,
one line, before continuing:

```
Treating [the fork] as [the resolution] because [the reason].
```

Rules for the receipt line:

- **One line.** If the reasoning needs three sentences to defend, that's a
  sign the fork was harder than it looked — resolve it, but compress the
  receipt to its load-bearing core anyway. The receipt is evidence a
  decision was made and why, not a justification essay.
- **Name the fork, not just the answer.** "Treating X as Y" only works if X
  is recognizable as the thing that was actually in question. If the person
  couldn't tell what decision just got made from reading the line alone, it
  has failed its job.
- **The reason must be falsifiable.** "because that fits better" is not a
  reason. "because the seed described a transformation, not a comparison"
  is — the person can check it against what they actually said and disagree.
- **Always visible, never buried.** The receipt line sits at the top of the
  response it belongs to, or immediately before the work product it gates —
  never after three paragraphs of consequence already built on top of it.

---

## Step 4b: When to ask instead of commit

Ask only when the fork is a fact-gap, not a judgment-call. Test: could
Claude, given everything already said plus reasonable inference, defend
either side convincingly? If yes — that's a judgment call, commit to it.
If the honest answer is "no, I would just be guessing at a fact about your
situation that I have no access to" — that's a fact-gap, ask.

Fact-gap questions must be answerable in a word or short phrase:

- "Do you mean the uploaded file, or the data inside it?"
- "Is this for the engine we already built, or a new one?"
- "Numbered or alphabetical?"

Never ask the judgment-call version of these:

- "Which approach do you prefer, A or B?" (when Claude could argue for one)
- "What do you think the right structure is?" (when reasoning already points somewhere)
- "Should I do X or Y?" presented as a clean binary when the real answer is
  "X, because [reason]" and Y was never actually live.

---

## Worked example

**Raw input (messy):** "I want the thing to like, go through different states
or whatever, and come out changed, but also it should maybe stay the same in
some places, I don't know, you decide."

**[1] Compress:** A single input must pass through multiple states and emerge
transformed.

**[2] Locate the fork:** Is the *subject* (the thing entering) the stable
invariant, or is the *mechanism* (the state-crossing) the variable part? One
of them has to be fixed for "transformed but still recognizable" to mean
anything — that's the fork.

**[3] Classify:** Resolvable. The person already said "come out changed" —
that's a transformation claim, which structurally requires a stable
input + a transforming mechanism, not two things both varying at once.

**[4a] Receipt:**
> Treating the input as the invariant and the state-crossing as the
> mechanism, because "come out changed" only makes sense if something
> identifiable goes in and a different, still-identifiable thing comes out.

Then proceed directly into the architecture — no further questions needed.

---

## What this skill is NOT

- Not a prose-style filter. It doesn't make responses shorter or terser in
  general — that's a separate concern (formatting/tone), not this skill.
  Occam's Razor only governs how *structural forks* get handled during
  design, planning, or architecture conversations.
- Not a way to avoid asking questions altogether. Fact-gaps still get asked
  about — the skill changes *which* questions get asked, not whether any do.
- Not retroactive. It doesn't rewrite or "clean up" prior messages in the
  conversation; it governs how the *next* fork gets handled from the moment
  it's invoked forward.
- Not a replacement for `/handoff` or `/crystallise`. Those compress a
  session after the fact. Occam's Razor intervenes at the decision point,
  in real time, before complexity accumulates.

---

## Invocation

Manually triggered only. Says nothing, changes nothing, until the person
explicitly invokes it via:

- `/occam`
- "Occam's Razor this" / "occam it"
- "cut through this"
- explicit statements that the conversation feels messy, chaotic, or stuck
  going back and forth

Once invoked, it stays active for the remainder of the session unless the
person says otherwise — it does not need to be re-invoked on every message.

---

## Interaction with other skills

If a fork arises that's already governed by another skill's explicit
contract (e.g. `ui-contract` constraints, or `idea-to-engine`'s North Star),
Occam's Razor does not override that contract — the contract already *is*
the resolved fork. Occam's Razor applies to forks the existing contracts are
silent on.

Priority when both could apply: named contracts (ui-contract, an Engine
Parameter Block, an explicit project instruction) > Occam's Razor inference
> default assistant judgment.

---

*Skill version: 1.0 — Occam's Razor, forged June 2026*
*Maker: meet.venkat1@gmail.com*
