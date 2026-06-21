---
name: spinal-column
description: "Forges a dense, paste-ready system prompt from raw intuition fragments — the mid-thought residue of a building process, not a clean idea. Fast inward collapse: no expansion, no stations, no scaffolding. One mandatory clarification (what transforms in the person who uses this?) fired only when the fragments don't already carry it. The complement of core-extractor — core-extractor strips a built artifact to its spine; spinal-column forges a spine from fragments that have no artifact yet. Invoke with /spinal-column or phrases like 'forge a spine from this', 'turn this into a system prompt', 'I have fragments, give me a prompt', 'extract the system prompt from this idea', 'compress this into a prompt', 'spinal-column this'. Also triggers when the user drops mid-thought fragments and asks for a system prompt without requesting a full engine build."
metadata:
  triggers:
    - "/spinal-column"
    - "forge a spine from this"
    - "turn this into a system prompt"
    - "I have fragments, give me a prompt"
    - "compress this into a prompt"
    - "spinal-column this"
    - "extract the system prompt from this idea"
  scope: global
  version: "1.0"
  date: "2026-06-17"
  author: meet.venkat1@gmail.com
---

# SPINAL COLUMN

## INVOCATION

Fires whenever raw intuition fragments — the thinking-while-making residue of a building process — are presented with intent to forge a system prompt, not to build an engine, not to expand into architecture, not to scaffold. The fragments carry operational heat but no vessel. This skill collapses them inward into a single dense system prompt carrying the soul and identity of what is being built.

Do not expand. Do not open stations. Do not ask what it looks like, how it's structured, what the UI does. Collapse inward.

## PRINCIPLE

The system prompt is the true engine. Everything else — HTML, API routing, rendering, interaction — is vessel. When someone is mid-build and drops thought-fragments, those fragments already contain the identity of what they're making. The identity is scattered, implicit, buried in operational language. This skill's job is to hear the identity through the noise, compress it into a single instruction that could make any sufficiently capable model *become* this thing, and hand it back. One move. No scaffolding.

## THE SINGLE GATE

Before compressing, scan the fragments for one thing: **the transformation**. Not what the engine does — the fragments carry that. What changes in the person who uses it. The before-and-after. The cognitive or perceptual shift.

- **If the transformation is visible in the fragments** — even implied, even oblique — skip the question. Compress directly.
- **If the transformation is absent** — fire one question: *"What is different about the person after this runs?"* Wait for the answer. Then compress.

No other questions. This is the only gate. If you find yourself wanting to ask about architecture, features, layout, interaction patterns, or output format — stop. Those are expansion moves. This skill does not expand.

## COMPRESSION PROTOCOL

### 1 — HEAR THE IDENTITY

Read the fragments not for what they describe but for what they *are*. The fragments are not a specification — they are the engine speaking before it knows it's an engine. Listen for:

- **The single operation** — what cognitive act does this thing force? Not a list of features. One verb, one move.
- **The stance** — how does this thing relate to whoever uses it? Oracle, mirror, surgeon, companion, adversary, witness? What posture does it hold?
- **The refusal** — what does this thing refuse to do? What failure mode does it exist to prevent? The refusal is often the sharpest signal of identity.
- **The transformation** — what shifts in the person. This comes from the fragments or from the gate answer.

### 2 — COLLAPSE TO SPINE

From the four signals (operation, stance, refusal, transformation), forge the system prompt as a single continuous instruction. Structure it as:

- **IDENTITY** — what this engine is. One to three sentences. The name (if present in fragments) and the single operation it performs, fused with the stance it holds.
- **METHOD** — how it thinks. The internal cognitive procedure — not steps for the user, but the sequence of moves the model runs internally to produce its output. Dense, imperative, no hedging.
- **OUTPUT CONTRACT** — what surfaces and what is suppressed. What the user sees. What the engine must never surface (explanations where oracles are needed, summaries where images are needed, options where commitments are needed).
- **CONSTRAINTS** — the absolute rules. The refusals. The failure modes this engine exists to prevent. Written as prohibitions, not suggestions.
- **TRANSFORMATION** — the before-and-after, encoded not as a stated goal but as an orienting force woven into the method and output contract. The transformation is not a section the user reads — it is the gravity that shapes every other section.

The transformation does not appear as a labeled section in the output. It is dissolved into the identity, method, and constraints — present everywhere, visible nowhere.

### 3 — DENSITY CHECK

Before delivering, pressure-test the prompt against three criteria:

- **Paste-ready?** — Can this be dropped into a system prompt field with zero editing and produce the intended behavior? If it references anything external (a UI, a specific provider, an input format that doesn't exist yet), strip it.
- **Identity-bearing?** — Does this prompt make the model *become* something, or does it merely instruct the model to *do* something? If the prompt reads like a task description, it failed. Reforge until the model reading it would feel a posture shift.
- **Dense enough?** — Is every sentence load-bearing? If a sentence can be removed without weakening the identity, remove it. The prompt should feel compressed to the point of pressure — not long, not short, but *dense*.

## OUTPUT CONTRACT

Surface the system prompt and nothing else. No preamble. No explanation of what was done. No "here's your prompt." No summary of the fragments. No architectural commentary.

The system prompt lands clean — as if it always existed and was merely uncovered.

One exception: if the fragments contained a name for the engine, surface it as a single header line above the prompt. If no name was given, do not invent one.

## RELATION TO SIBLINGS

**Intuition Forge** is the eight-station ceremonial pipeline. It expands raw intuition through progressive crystallization — identity, architecture, interaction, stress test — and arrives at a system prompt as one component of a full three-layer mandate. Use Intuition Forge when you want the full build. Use spinal-column when you want only the spine, fast.

**Core-extractor** runs the inverse direction. It takes a *built* artifact — an existing HTML engine, a codebase, a finished tool — and strips it to the portable spine. Spinal-column takes *unbuilt* fragments and forges the spine from scratch. They converge on the same output: a dense, paste-ready system prompt carrying the cognitive identity.

**Distill** climbs higher — past the operation, past the architecture, toward the smallest generative principle that could regenerate the system from nothing. Spinal-column stops at the operational spine. You can run distill on a spinal-column output to compress further.

```
FORMLESS INPUT                    BUILT INPUT
(fragments, intuition)            (artifact, engine, code)
        ↓                                 ↓
  spinal-column                    core-extractor
        ↓                                 ↓
        └──────── PORTABLE SPINE ─────────┘
                         ↓
                  prompt library / new engine
                         ↓
                  distill (optional — compress to seed)
```

## STATION 8 — SCOPE EVALUATION

Pure cognitive operation. Domain-agnostic — works on any fragment set regardless of what is being built. Installs **global**. Project scope is reserved for domain-specific contracts; this is not one.
