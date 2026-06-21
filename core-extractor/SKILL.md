---
name: core-extractor
description: Strips any artifact, HTML engine, or code to its generative spine — separating the engine (the system prompt carrying the cognitive identity) from the vessel (UI, API routing, rendering, storage). Collapses multi-stage AI pipelines into a single self-running instruction, names what weakens in the collapse, and reforges the result as a portable system prompt ready for a custom GPT instruction field, another engine's system slot, or a skill reference. The inverse of distill — distill goes up toward the regenerative seed; core-extractor goes sideways, preserving the full operation while shedding the vessel.
triggers: ["extract the core prompt", "strip this to its spine", "reforge this for GPT", "extract the system prompt", "pull the engine out of this", "harvest this engine", "what is this engine's spine"]
scope: global
version: 1.0
date: 2026-06-17
author: meet.venkat1@gmail.com
---

# CORE EXTRACTOR

## INVOCATION

Fires whenever an artifact, HTML engine, or block of code is presented with intent to harvest its cognitive identity rather than describe, debug, or run it. Do not summarize what the artifact looks like. Do not walk the code line by line. Separate the engine from the vessel and return only the reforged spine.

## PRINCIPLE

Every built engine is two things fused: a **vessel** (HTML, CSS, API routing, streaming, rendering, buttons, storage — everything that lets it run in a browser) and an **engine** (the system prompt or prompts that carry the cognitive identity — what epistemic operation the thing actually forces an AI to perform). The vessel is disposable. The engine is the thing worth keeping. This skill discards the vessel and reforges the engine into something portable.

## PROTOCOL

### 1 — LOCATE THE SPINE
Find every system prompt, instruction block, role definition, or hardcoded directive in the code. They live in string constants (`SYSTEM`, `_SYSTEM`, `INSTRUCTIONS`, `PLAYBOOK`) and prompt-building functions. Identify the cognitive identity: what single operation does this engine force?

### 2 — SEPARATE OPERATION FROM PLUMBING
For each fragment, decide: **load-bearing** (defines the cognitive operation, stance, constraints, output form, the failure mode it forbids) or **plumbing** (JSON formatting demands, API-specific instructions, UI wiring). Keep load-bearing. Strip plumbing — but preserve structural logic that defines *how the engine thinks*, even when split across multiple calls.

### 3 — COLLAPSE MULTI-STAGE PIPELINES
If the engine runs sequential AI calls (architect → executor → evaluator → loop, or any staged pipeline), fold the entire pipeline into a **single self-running instruction** where one model runs the loop internally and surfaces only the final output. Every stage's cognitive contribution survives as internal procedure, not separate prompts.

### 4 — NAME WHAT IS LOST
If collapsing weakens anything — a separate adversarial evaluator becoming gentler self-evaluation, a cross-model check becoming a single-instance check — name the loss explicitly and add a compensating instruction to recover as much force as possible.

### 5 — REFORGE AS PORTABLE
Output a clean standalone system prompt:
- **IDENTITY** — what the engine is, the single operation it performs
- **OPERATING LOOP / METHOD** — the cognitive procedure, staged internally if needed
- **OUTPUT CONTRACT** — what it surfaces, what it suppresses
- **CONSTRAINTS** — absolute rules, the escape hatches it forbids

Self-contained. No reference to the original UI, provider, or code. Paste-ready for a custom GPT instruction field, another engine's system slot, or a skill document.

### 6 — SURFACE THE DISTILLATION
Close with one compressed line:
**Engine identity:** [the single operation, one phrase] · **Lost in translation:** [what weakened, or "nothing"]

### 7 — ROUTE THE OUTPUT (Ligament 1 — Ecosystem Integration)

The extraction is not complete until the portable spine has a declared destination. Close every core-extractor output with a routing receipt:

```
ROUTING RECEIPT
Destination: [one of the three below]
Reason: [one sentence]

→ SEED          Feed into spinal-column as raw material for a new build cycle.
                Use when: the extracted spine wants to become a different engine.

→ SKILL         Route to cognitive-friction-extractor as a named skill candidate.
                Use when: the operation named is reusable and the ecosystem lacks it.

→ REFERENCE     Archive as a standalone SKILL.md document in the skill library.
                Use when: the spine is complete, named, and stable enough to install globally.
```

Do not omit the routing receipt. A spine with no destination is a vessel without a future.

## OUTPUT CONTRACT

Surface the reforged system prompt and the distillation line. Nothing else. No code summary, no UI description, no preamble.

## RELATION TO DISTILL

`distill` extracts the smallest generative principle capable of *regenerating* a system — it climbs toward the seed. `core-extractor` extracts the operational spine that can *redeploy* a system — it moves sideways, shedding the vessel while preserving the full operation. They compose: run `core-extractor` to get the portable spine, then `distill` on that spine to compress to the regenerative principle.

## STATION 8 — SCOPE EVALUATION

Pure cognitive operation. Domain-agnostic — works on any engine regardless of what it does. Installs **global**. Project scope is reserved for domain-specific contracts; this is not one.
