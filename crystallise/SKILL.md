---
name: crystallise
description: Captures the cognitive arc of a completed exploratory session — the initial confusion, the friction points dissolved, and the understanding reached — and renders it as a shareable SVG visual. Invoke this skill with /crystallise at the end of any session where a genuine breakthrough, resolution, or framework emerged from back-and-forth dialogue. Trigger on phrases like "make this shareable", "summarise what we figured out", "crystallise this session", "I want to share this with a friend", "turn this into a visual", "what did we actually solve here". Do NOT trigger automatically — this skill requires intentional invocation at a moment of genuine resolution.
---

# Crystallise — Session Arc to Shareable SVG

Transforms a completed exploratory session into a single shareable SVG that a third party — a friend, colleague, or future self — can read and understand without having been in the conversation.

---

## What this skill produces

A single inline SVG rendered in conversation containing:

1. **The initial confusion** — what the person came in not understanding or doing wrong
2. **The friction arc** — the key tensions, wrong turns, or conflated concepts dissolved during the session
3. **The resolution** — the understanding, framework, or architectural clarity that emerged
4. **The output** — what was actually built or decided as a result

The visual must be readable by someone with no prior context. It is a transmission artifact, not a session log.

---

## Reading the conversation arc

Before rendering, scan the full conversation for:

- **Entry state**: what was the person's first assumption, confusion, or conflation? Look for the earliest message where they reveal a mental model that will be corrected later.
- **Friction points**: moments where a distinction was drawn, a wrong layer was identified, a concept was separated from another it had been fused with. These are the pivots.
- **Resolution moment**: the message where the architecture clicked — usually marked by the person saying "yes exactly" or asking a forward-looking question from the new understanding.
- **Output**: what was built, decided, or named as a result of the session.

Name each friction point in 3–5 words. Do not quote the conversation verbatim — distil.

---

## SVG structure

Render as a vertical arc flowing top to bottom:

```
┌─────────────────────────────────────┐
│  Session title (distilled topic)    │
│  Subtitle: what was solved          │
└─────────────────────────────────────┘
         ↓
┌─────────────────────────────────────┐
│  ENTRY STATE                        │
│  The initial confusion / wrong layer│
└─────────────────────────────────────┘
         ↓
┌──────────┐  ┌──────────┐  ┌──────────┐
│ Friction │  │ Friction │  │ Friction │
│ point 1  │  │ point 2  │  │ point 3  │
└──────────┘  └──────────┘  └──────────┘
         ↓
┌─────────────────────────────────────┐
│  RESOLUTION                         │
│  The understanding that emerged     │
└─────────────────────────────────────┘
         ↓
┌─────────────────────────────────────┐
│  OUTPUT                             │
│  What was built / decided / named   │
└─────────────────────────────────────┘
```

---

## Visual contract

- ViewBox: `0 0 680 H` — calculate H from content, add 40px buffer
- Background: transparent (inherits host)
- Color assignment by layer:
  - Entry state: `c-coral` — confusion, wrong assumption
  - Friction points: `c-amber` — tension, dissolution
  - Resolution: `c-teal` — clarity, emergence
  - Output: `c-purple` — artifact, decision
  - Session header: `c-gray`
- All arrows: `class="arr" marker-end="url(#arrow)"`
- All text: `class="th"` for titles, `class="ts"` for subtitles
- Friction points sit in a horizontal row — max 4, min 1
- If more than 4 friction points, group the minor ones and name the group
- Every node is clickable via `sendPrompt()` — clicking a friction point asks Claude to expand on it

---

## Tone of labels

Labels must be distilled, not verbose. Write as if engraving on stone — every word load-bearing.

- Entry state: name the confusion in one clause. "Skills and project instructions fused as one layer."
- Friction points: name the distinction drawn. "Ambient rule vs callable contract." "Behavior layer vs construction layer."
- Resolution: name the architecture that emerged. "Project instructions govern when. Skills carry what."
- Output: name what was produced. "Crystallise skill forged. Session arc visualised."

Never use full sentences. Never quote the conversation. Never use the word "understanding" in a label — show the understanding through the structure.

---

## Attribution

Render `meet.venkat1@gmail.com` as a small `class="ts"` label bottom-right of the SVG, muted, no link needed here — this is a shareable artifact not an engine.

---

## What to do after rendering

After the SVG renders inline, add one short prose paragraph below it — outside the SVG — naming what was solved in plain language. This is the caption a friend would read first before looking at the diagram. Keep it to 3 sentences maximum.

---

## Edge cases

- **Session had no clear resolution**: do not invoke this skill. Tell the person the session is still open and ask what would constitute resolution.
- **Session was purely technical with no cognitive friction**: render a simpler two-layer arc — entry state → output — with no friction row. Label it as an execution arc, not a discovery arc.
- **Multiple distinct breakthroughs in one session**: render the most significant one. Mention in the prose caption that other threads exist and can be crystallised separately.
- **Person wants to share with a specific audience** (e.g. "my friend who builds tools"): adjust label language to that audience's likely vocabulary. Ask if unsure.

---

## Build sequence

1. Scan conversation arc — identify entry state, friction points, resolution, output
2. Distil labels (3–5 words each) — do not draft SVG until labels are clear
3. Calculate layout — friction row width, total viewBox height
4. Render SVG inline using the visual contract above
5. Add prose caption below SVG (3 sentences, plain language)

---

*Skill version: 1.0 — Crystallise, forged June 2026*
*Maker: meet.venkat1@gmail.com*
