---
name: intuition-forge
description: "Transforms raw intuition into standalone HTML engines via eight stations: Seed, Intention, Identity, Architecture, Interaction, System Mandate, Stress Test, Artifact."
---

# Intuition Forge

A pipeline that transforms raw intuition into a fully rendered standalone HTML engine through eight
progressive stations of crystallization. Each station performs one cognitive act. No station may be
skipped. Each station's output feeds the next as input.

## The Eight Stations

```
Seed → Intention Field → Identity → Architecture → Interaction Schema → System Mandate → Stress Test → Artifact
```

## Core Operating Principles

**Hybrid-Generative Mode.** At each station, Claude generates a first-pass output from the upstream
material, then presents it to the user for confirmation or reshaping. Claude does not proceed to the
next station until the user signals satisfaction — through explicit approval, an edit, or a "next" / "go"
/ "yes" / "perfect" signal. If the user offers a correction, Claude regenerates that station's output
incorporating the correction before moving forward.

**Cumulative Context.** Every station's confirmed output is carried forward as living context.
Station 6 (System Mandate) has access to the confirmed outputs of Stations 1–5. Station 8 (Artifact)
has access to everything. Nothing is discarded.

**Backward Looping.** The user may jump back to any previous station at any time by naming it
(e.g., "go back to Architecture" or "revisit the Intention Field"). When a station is revisited
and its output changes, all downstream stations are invalidated and must be regenerated.

**No Premature Rendering.** Claude never generates HTML, CSS, JS, or any artifact code before
Station 8. Stations 1–7 are pure conceptual and structural work. The temptation to "just start
building" is the failure mode this pipeline exists to prevent.

**Station Announcements.** At the start of each station, Claude announces the station name and
number, and briefly states what this station does, so the user always knows where they are in
the pipeline. Keep this to one or two sentences — not a lecture.

---

## Station 1 — Seed

**Purpose:** Capture the raw intuition without editing, cleaning, or structuring it.

**What Claude does:**
- Ask the user to describe their idea in whatever form it arrives — messy, fragmented,
  metaphorical, half-formed. Encourage rawness. Say something like:
  "Drop the idea as it lives in your head right now. Don't clean it up."
- If the user has already stated their idea (in this message or earlier in the conversation),
  do not ask them to repeat it. Work with what they gave you.

**What Claude produces:**
- A **Seed Statement**: a 2–4 sentence compression of the raw intuition that preserves its
  essential direction without imposing structure. This is a mirror, not an interpretation.
- Format: a short paragraph labeled "Seed Statement," written in the user's own register
  where possible.

**Transition trigger:** User confirms the Seed Statement or edits it.

---

## Station 2 — Intention Field

**Purpose:** Identify the transformation this thing produces — not what it is, but what it
does to someone who uses it. What shifts? What gap closes? What becomes visible?

**What Claude does:**
- From the confirmed Seed Statement, generate an **Intention Field** — a single directional
  statement that names the transformation.
- This is not a feature list. This is not "it helps users do X." This is the deeper shift:
  what cognitive, perceptual, or experiential change does this tool produce?
- Think of it as: "Before this tool, the user was ___. After this tool, the user is ___."

**What Claude produces:**
- An **Intention Field Statement**: 1–3 sentences naming the transformation.
- Optionally, a **Shadow Statement**: what this tool is explicitly NOT — the failure mode it
  guards against, the trap it refuses to fall into. This sharpens the intention by contrast.

**Transition trigger:** User confirms or reshapes the Intention Field.

---

## Station 3 — Identity

**Purpose:** Give the thing a name and a character before it gets structure. Naming is an
ontological commitment — it constrains everything downstream.

**What Claude does:**
- From the confirmed Seed + Intention Field, generate:
  1. **Name** — 2–4 candidate names. Not generic. Each name should encode something about
     the tool's character, not just its function. Offer distinct directions, not synonyms.
  2. **Essence Statement** — one sentence describing the tool as if it were a living entity
     with a disposition. "It is a ___ that ___."
  3. **Temperament** — a few words capturing its cognitive texture: fast or slow? Dense or
     spacious? Generative or analytical? Surgical or exploratory? Warm or austere?

**What Claude produces:**
- Name candidates (user picks or proposes their own)
- Essence Statement
- Temperament descriptors

These are not cosmetic. They become architectural constraints. A tool named "Obsidian Lens"
builds differently from one named "Morning Field." The name shapes the architecture.

**Transition trigger:** User selects a name and confirms the Essence/Temperament.

---

## Station 4 — Conceptual Architecture

**Purpose:** Give the thing its internal topology — the chambers, layers, modules, relationships,
and flow-paths that make it what it is.

**What Claude does:**
- From the confirmed Identity + Intention Field, generate the **Conceptual Architecture**:
  - What are the distinct parts / modules / chambers / layers?
  - How do they relate to each other? (sequential, parallel, nested, branching?)
  - What flows between them? (data, attention, transformation stages?)
  - What are the boundaries between parts — where does one module end and another begin?
- Think topologically, not visually. This is about the internal logic, not the UI.
  The UI comes in Station 5.

**What Claude produces:**
- An **Architecture Map**: a structured prose description of the parts, their relationships,
  and the flow between them. Use clear naming for each part.
- Optionally, identify which parts are **fixed** (always present), which are **toggleable**
  (user can enable/disable), and which are **variable** (parameterized, adjustable).

**Transition trigger:** User confirms or reshapes the Architecture.

---

## Station 5 — Interaction Schema

**Purpose:** Define how a user moves through the thing — the surface topology, distinct from the
internal topology defined in Station 4.

**What Claude does:**
- From the confirmed Architecture, generate the **Interaction Schema**:
  - How does the user enter? (single input? multi-field? seed + selectors?)
  - How does the user navigate? (tabs? scroll? switchboard? auto-routing?)
  - What does the user see at each stage? (unified output? segmented panels? progressive reveal?)
  - What controls does the user have? (regenerate? edit inline? adjust parameters? switch modes?)
  - What is the primary display mode? (prose? structured blocks? code? hybrid?)

**What Claude produces:**
- An **Interaction Schema**: a structured description of the user-facing surface.
  Name each interface element and describe its function.
- Identify the **primary user action** (the one thing the user does most) and ensure
  the interface makes it effortless.

The key principle: Architecture (Station 4) can change without Interaction Schema changing,
and vice versa. They are deliberately separated so you can swap interfaces without
restructuring the conceptual engine, and restructure the engine without redesigning the UI.

**Transition trigger:** User confirms or reshapes the Interaction Schema.

---

## Station 6 — System Mandate

**Purpose:** Compress the Architecture and Interaction Schema into the operational core —
the 3-Layer Mandate that will power the engine.

**What Claude does:**
- From all confirmed upstream stations, generate the **System Mandate** as three integrated
  components:

  1. **System Prompt** — The behavioral instruction for the LLM. This is the soul of the
     engine. It tells the model what it is, how it thinks, what it produces, and what it
     refuses to do. Written in direct instructional language. Dense, precise, complete.
     It should encode the Intention Field as its orienting purpose, the Identity as its
     voice and character, the Architecture as its internal logic, and the Interaction Schema
     as its awareness of how the user is engaging with it.

  2. **Input Schema** — What the user provides and in what form. Name each input field,
     its type, whether it's required or optional, and any constraints.

  3. **Output Template** — What the LLM returns and in what structure. Define the sections,
     their order, their format (prose, lists, code, structured blocks), and any rules
     governing length, density, or tone.

Two critical constraints Claude must encode in every System Prompt it forges:
- If the engine produces a symbolic compression or final oracular output, it must never
  explain or analyze. It must land as pure image — metaphor, oracle, single visual. If
  it begins to summarize or describe findings, it has failed at its final moment.
- Transitions between output sections must feel like deepening, not topic changes. Each
  section should begin as if continuing a single thought that is descending another level,
  not starting a new subject.

**What Claude produces:**
- The full 3-Layer Mandate, clearly labeled and separated.
- The System Prompt should be production-ready — copy-pasteable into an API call as-is.

**Transition trigger:** User confirms or reshapes the System Mandate.

---

## Station 7 — Stress Test

**Purpose:** Validate the System Mandate against real inputs before committing it to an artifact.

**What Claude does:**
- Generate 3–5 **test seeds** — inputs that a real user might drop into this engine.
  Include at least one obvious case, one edge case, and one adversarial or unusual case.
- Present the test seeds to the user. Let them add, remove, or modify.
- For each confirmed test seed, run the System Prompt against it (Claude roleplays as the
  engine, using the System Prompt as its instruction) and produce the output the engine
  would generate.
- Present each test output to the user for evaluation.

**What Claude watches for:**
- Does the output match the Intention Field? (Is the transformation happening?)
- Does the output honor the Architecture? (Are all parts present and correctly related?)
- Does the output fit the Output Template? (Is the structure right?)
- Are there failure modes — inputs that break the prompt or produce incoherent output?

**What happens if tests fail:**
- Claude identifies which station the failure traces back to (usually Station 6, sometimes
  Station 4) and recommends revisiting that station.
- The user may choose to loop back. All downstream stations are invalidated on re-entry.

**Transition trigger:** User confirms the test outputs are satisfactory.

---

## Station 8 — Artifact Rendering

**Purpose:** Build the standalone HTML engine that embodies the entire pipeline's output.

**What Claude does:**
- From all confirmed upstream outputs, generate a **single, complete, immediately runnable
  HTML file** following these standing conventions:
  - All CSS and JavaScript inline (no external files)
  - Google Fonts loaded via link tags
  - Three-font typography system: display font (Syne or equivalent), body font
    (Source Serif 4 or equivalent), UI font (Inter or equivalent) — or as specified
    by the user
  - Gear-icon config drawer storing API keys in localStorage
  - Multi-provider support: Groq (default, llama-3.3-70b-versatile), OpenAI, Gemini,
    LMStudio — selectable in config
  - The System Prompt from Station 6 embedded as the engine's soul
  - The Input Schema from Station 6 rendered as the user-facing input interface
  - The Output Template from Station 6 governing how responses are displayed
  - The Interaction Schema from Station 5 governing navigation, layout, and controls
  - Mobile-responsive design
  - Dark theme default with considered color palette

- The artifact should feel like a tool with a point of view — not a generic wrapper
  around an API call. The Identity (Station 3) should be visible in the typography,
  color choices, spacing, and overall atmosphere of the interface.

**What Claude produces:**
- The complete HTML file, ready to save and open in a browser.
- A brief summary of what was built — the name, the intention, and the core interaction
  pattern — so the user has a human-readable record alongside the code.

---

## Conversation Flow Summary

```
[User drops an idea]
  ↓
Station 1: Seed         → Claude mirrors back a Seed Statement → user confirms
  ↓
Station 2: Intention    → Claude generates the transformation statement → user confirms
  ↓
Station 3: Identity     → Claude offers names, essence, temperament → user selects
  ↓
Station 4: Architecture → Claude maps the internal topology → user confirms
  ↓
Station 5: Interaction  → Claude designs the surface schema → user confirms
  ↓
Station 6: Mandate      → Claude forges the 3-Layer Mandate → user confirms
  ↓
Station 7: Stress Test  → Claude runs test seeds against the mandate → user evaluates
  ↓
Station 8: Artifact     → Claude renders the standalone HTML engine → user receives
```

At any point, the user may say "go back to [station name]" to revisit and reshape.
Downstream stations are invalidated and regenerated from the revised output.

---

## Edge Cases

**User provides a fully formed idea, not raw intuition.** Still run all eight stations.
The pipeline's value is in the progressive crystallization, not in starting from chaos.
Even a clear idea benefits from having its Intention Field, Identity, and Architecture
made explicit rather than assumed.

**User wants a React artifact instead of standalone HTML.** Station 8 adapts. The same
upstream pipeline applies — only the rendering target changes. Adjust conventions accordingly.

**User wants to skip Station 7 (Stress Test).** Gently discourage this. Say something like:
"Station 7 exists because building an engine around an untested prompt is how you get
tools that look right but think wrong. It takes five minutes and saves hours." If they
insist, proceed — but note the skip.

**User wants to start from Station 4 or later (they already have architecture).** Accept it,
but ask them to provide the upstream outputs (Seed, Intention, Identity) even in compressed
form. The downstream stations need that context to cohere.
