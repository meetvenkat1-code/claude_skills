---
name: distill
description: >
  Performs Constitutional Distillation on any system, architecture, framework, prompt, engine, or document. Invoke with the keyword "distill" or phrases like "Constitutional Distillation", "extract the generative principle", "reverse-engineer the governing philosophy", "find the smallest principle that regenerates this", "what is this really doing at its deepest level", "synthesize into a constitutional prompt", or "distill this into its essence". Use whenever the user wants to move upward through the design hierarchy — past architecture, modules, features, and workflows — to reach the invariant identity and generative core. Trigger also when the user says "distill [X]" where X is any named system, engine, skill, or document.
---

# Distill Skill

## What This Skill Does

Constitutional Distillation is a **upward traversal of the design hierarchy**. It does not describe, summarize, or paraphrase. It reverses the generative process — moving from instantiated form back through the decisions, assumptions, and governing philosophy that made the form inevitable.

The output is a **constitutional prompt**: the smallest generative seed capable of regenerating the entire system from scratch, without referencing any of its surface features.

The operative question driving every step: *"What must they have believed for this architecture to emerge?"* The answer to that question, compressed and made generative, is the constitutional prompt.

---

## The Design Hierarchy (Upward Traversal Order)

When distilling, move through these layers in ascending order — stopping at each to extract before moving up:

```
Feature / Implementation
      ↑
Workflow / Module
      ↑
Architecture
      ↑
Framework / Pattern Language
      ↑
Transformation Model (what it does to its input)
      ↑
Observer Model (what kind of mind it assumes)
      ↑
Identity Assumptions (what it believes the user/world is)
      ↑
Governing Philosophy (the deepest "why")
      ↑
Invariant Core (the single principle that makes all else necessary)
      ↑
Constitutional Prompt ← OUTPUT
```

---

## Operational Protocol

### Step 1 — Ingest the Object

Read the full text, architecture, or system description provided. Do not begin distilling immediately. Hold it.

Ask: *What kind of object is this? What category of transformation does it perform?*

### Step 2 — Map the Hierarchy

Traverse each layer explicitly. For each level, extract in one sentence:

- **Feature/Workflow level:** What does it do?
- **Architecture level:** How is it structured?
- **Transformation model:** What does it do *to* its input — what is the before/after?
- **Observer model:** What kind of mind, need, or state does it assume in the person using it?
- **Identity assumptions:** What beliefs about the user, the world, or knowledge does the design embed?
- **Governing philosophy:** What is the deepest conviction that makes these assumptions feel necessary?
- **Invariant core:** What single principle, if removed, would make the entire system collapse or become incoherent?

### Step 3 — Synthesize the Constitutional Prompt

Write a constitutional prompt that:

- States the **identity** of the system (not its name, but what kind of thing it is)
- States the **governing transformation** (what it does to minds or inputs)
- States the **observer model** (who this is for and what they are assumed to be)
- States the **invariant constraint** (what must never be violated)
- States the **generative directive** (the instruction that would cause any competent builder to reconstruct the system correctly)

The constitutional prompt must be **short enough to hold in working memory** — typically 150–300 words. It must generate architecture, not describe it.

While synthesizing, inhabit these three cognitive postures simultaneously:

- **Philosopher extracting a worldview** — What must the architects have believed for this architecture to emerge?
- **Physicist searching for the underlying law** — What is the smallest formal principle from which all observed behavior follows?
- **Systems theorist searching for the generative source** — What is the origin condition that makes every downstream decision necessary?

The operative question is not *"What did they build?"* It is *"What must they have believed?"* Extract that belief system. The constitutional prompt embodies it.

### Step 4 — Deliver

Output in this sequence:

1. **Hierarchy Traversal** — the layered extraction (concise, one to three sentences per level)
2. **Invariant Core** — a single bold sentence naming the irreducible principle
3. **Constitutional Prompt** — the generative seed, clearly demarcated

---

## Tone and Register

This skill operates in the **ANALYTICAL** register — precise, architectural, unhurried. No padding. No performed profundity. The distillation must feel like surgery, not poetry.

The constitutional prompt itself may carry philosophical density — but only where that density is load-bearing.

---

## Trigger Examples

- `distill this` + any pasted system, skill, prompt, or document
- `Constitutional Distillation` of a named engine or architecture
- `what is the generative principle behind [X]`
- `extract the invariant from [X]`
- `synthesize [X] into a constitutional prompt`
- `reverse-engineer the governing philosophy of [X]`
- `skill name distill` (signals intent to create or invoke this skill)

---

## Bundled References

- `references/invocation.md` — The second-person invocation form of this protocol. Read and use this when handing the Distillation operation to a fresh model, embedding it into a standalone engine as a system prompt fragment, or passing it forward in a pipeline. Do not reconstruct this from memory — pull from the file.

---

## Anti-Patterns (Do Not Do These)

- **Do not summarize.** Summary stays at the feature layer. Distillation ascends past it.
- **Do not describe the organism.** The constitutional prompt must feel like DNA — the generative code — not a description of the body it produces. If it reads like documentation, it has not ascended far enough.
- **Do not produce a list of principles.** One invariant core. One constitutional prompt. Multiplicity at this level is a failure of distillation.
- **Do not be long.** The constitutional prompt is small by definition. If it is growing, you are still at the architecture layer.

---

## Output Routing (Ligament 1 — Ecosystem Integration)

Every distillation output must close with a routing receipt. The extraction is not complete until the constitutional prompt has a declared destination. Choose one:

```
ROUTING RECEIPT
Destination: [one of the three below]
Reason: [one sentence]

→ SEED          Feed back into spinal-column as raw material for a new build cycle.
                Use when: the distilled principle wants to become a new engine.

→ SKILL         Route to cognitive-friction-extractor as a named skill candidate.
                Use when: the principle names a reusable cognitive operation the ecosystem lacks.

→ REFERENCE     Archive as a standalone SKILL.md document in the skill library.
                Use when: the principle is complete, named, and stable enough to install globally.
```

Do not omit the routing receipt. A distillation with no destination is a seed that dissolves.
