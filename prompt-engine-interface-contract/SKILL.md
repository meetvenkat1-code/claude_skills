---
name: Prompt Engine Interface Contract
description: A domain-specific interface and logic contract for building prompt-testing, prompt-management, and prompt-comparison tools. Encodes resolved friction from production builds across panel architecture, active prompt orientation, scratchpad modal, copy mechanism, stream safety, and design constraints. Invoke when building any tool whose primary purpose is testing or managing system prompts.
triggers:
  - "prompt engine"
  - "prompt tester"
  - "prompt library"
  - "system prompt manager"
  - "Apply Prompt Engine Interface Contract"
scope: domain-specific
registry: Therantai Skill Library
version: "1.0"
date: 2026-06
author: meet.venkat1@gmail.com
---

# SKILL — Prompt Engine Interface Contract

## What This Skill Is

A complete interface and logic contract for building any tool whose primary purpose is **testing, saving, comparing, or managing system prompts**. Encodes resolved friction from production builds. When invoked, this contract governs architecture, layout, interaction logic, and copy behaviour — no re-explanation required.

---

## Core Tension This Skill Solves

A single textarea at the bottom of a chat interface cannot scale to prompt comparison workflows. The user needs to author many named prompts, load any one as the active context, fire messages against it, and see the output — all without losing orientation or rebuilding state on every run.

---

## Station 1 — Use-Case First Gate

**Never accept spatial or visual descriptions as the starting point.**

Before any layout decision is made, establish:

1. **Core use case** — what is this tool solving that a plain textarea cannot?
2. **Primary user action loop** — what does the user do, in what sequence, on every session?
3. **Non-negotiables** — what must never break or be lost?

Only after these three are answered is layout released to model judgment. Spatial descriptions ("put it on the left," "a drawer from the right") lock the model into layout-puzzle solving instead of experience-problem solving. Use-case descriptions unlock structural inference.

**Trigger:** Any session where the user begins describing where elements should go before describing what the tool does — surface this gate immediately.

---

## Station 2 — Panel Architecture

```
LEFT PANEL     →     Prompt Library (saved, named, persistent)
RIGHT PANEL    →     Session History (current session only)
```

- **Left and right are never swapped.** Library is a reference object — it belongs on the primary reading side. History is a review object — it belongs on the trailing side.
- Both panels slide in from their respective edges. Only one panel open at a time — opening one closes the other.
- A single backdrop covers both; clicking it closes whichever panel is open.
- Panel toggle buttons sit in the header Zone B, flanking the provider selector.

---

## Station 3 — Prompt Library (Left Panel) Contract

- Pre-load with a minimum of 5 default prompts covering distinct cognitive registers (e.g. Neutral, Analytical, Depth-Psychological, Socratic, Creative).
- Each card shows: **name** (prominent) + **preview** (first ~100 chars, muted, 2-line clamp).
- Clicking the card body **selects** that prompt as active — highlights with accent border + ✓ mark.
- Pencil icon on each card **opens the scratchpad modal** for editing.
- `＋` button at bottom of panel **opens scratchpad modal** in new-prompt mode.
- Active selection persists in `localStorage` across reloads.
- All prompts persist in `localStorage`. Never session-only.

---

## Station 4 — Active Prompt Orientation (Mandatory)

**A named chip directly above the user input bar is non-negotiable.**

```
[ ⚡ Jungian Analyst ▸ ]   ← always visible, zero-click orientation
```

- The chip shows the name of the currently loaded system prompt.
- Clicking the chip opens the Library panel.
- If no prompt is selected, show a muted italic label: *"No system prompt selected — click Library to choose one"*
- The user must always know which system prompt is active **without opening any panel**. This is an orientation contract, not a convenience feature.

---

## Station 5 — Scratchpad Modal Contract

Prompt editing always happens in a **full overlay modal** — never inline, never in a small popover.

**Modal structure:**
```
┌─ HEADER ──────────────────────────────────┐
│  Title: "New System Prompt" / "Edit Prompt"  [✕] │
├─ BODY ─────────────────────────────────────┤
│  Label: PROMPT NAME                         │
│  [ name input — full width, prominent ]     │
│                                             │
│  Label: SYSTEM PROMPT                       │
│  [ textarea — min 260px height, monospace ] │
├─ FOOTER ───────────────────────────────────┤
│  [Delete]            [Cancel]  [Save Prompt]│
└────────────────────────────────────────────┘
```

- Delete button visible only in edit mode (not new-prompt mode).
- Esc key closes the modal.
- On save: update library, re-render cards, set as active if new.
- On delete: remove from library, clear active if it was the deleted prompt.

---

## Station 6 — Copy Mechanism (Artifact Context)

**Never use `navigator.clipboard.writeText()` inside iframe/artifact contexts.**

The Anthropic claude.ai artifact runner is a cross-origin iframe. The Clipboard API is blocked by browser security policy in this context. Silent failures are worse than no copy at all.

**Correct pattern:**
```
[⎘ Copy] button → reveals a pre-selected <textarea> below the output header
                    containing the raw response text
                    Label: "SELECT ALL → Ctrl+C / Cmd+C"
                    textarea.select() called on reveal
                    Click Copy again to collapse
```

- No clipboard API dependency.
- One `Ctrl+C` from reveal to copy.
- Works identically in artifact context and standalone HTML.

---

## Station 7 — Input Bar Contract

```
┌─ ACTIVE PROMPT CHIP ROW ──────────────────────┐
│  [ ⚡ Prompt Name ]  or  muted "no prompt" label │
├─ USER INPUT ROW ───────────────────────────────┤
│  [ user message textarea ]  [Clear]  [Run →]   │
└────────────────────────────────────────────────┘
```

- **System prompt textarea is permanently removed from the input bar.** It does not belong here — the library replaces it entirely.
- User input textarea: Enter to run, Shift+Enter for newline.
- Auto-resizes up to ~90px then scrolls.
- Clear button resets output area and user input only — does not touch the library or active prompt.

---

## Station 8 — API Routing Contract

Multi-provider routing in order of precedence:

| Provider | Default Model | Key Storage |
|---|---|---|
| Claude (Anthropic) | claude-sonnet-4-6 | Auto-routed in claude.ai — no key |
| Groq | llama-3.3-70b-versatile | `localStorage: hek_groq` |
| OpenAI | gpt-4o | `localStorage: hek_openai` |
| Gemini | gemini-1.5-pro | `localStorage: hek_gemini` |
| LM Studio | local | `localStorage: hek_lmstudio` (base URL) |

- Default provider: `claude` when running inside artifact, `groq` when running as standalone HTML.
- If a key is missing for the selected provider, show the warn banner and surface the gear panel.
- Keys stored under `hek_{provider}` prefix. Never hardcoded.

---

## Station 9 — Stream Safety (Three-Layer)

Every streaming call must implement:

1. **`[DONE]` sentinel** — cleanest termination, fire immediately on receipt.
2. **`stream.done` flag** — caught when the reader reports natural stream end.
3. **Idle timer** — 3000ms reset on every chunk; fires `finalize()` if stream goes silent.
4. **Hard timeout** — 20000ms absolute ceiling; fires `finalize()` regardless.

`finalize()` is idempotent — guarded by a `done` boolean. Only the first call executes.

---

## Station 10 — Design Constraints

- **Typography:** Space Grotesk (heading/identity) + system-ui (body). Syne is deprecated — descender clipping at weight 700+ in flex/grid containers. Do not use.
- **Zone A:** Compressed identity mark only — wordmark or abbreviation. Never repeat the H1 verbatim. "PE" or "∆PE" not "Prompt Engine."
- **Zone C:** `crafted by` in lowercase italic. Email below in normal weight. Header only — no footer attribution.
- **Background palette:** `#0a0a0f` void / `#12121a` surface / `#1a1a28` elevated / `#2a2a3d` border.
- **Accent:** `#7c6ef5` (violet). Provider dots: red/green/blue/purple/amber matching provider identity.
- **Chip dots (library):** left-side, glowing pulse, unique accent color per entry.
- **Tab dots (history):** right-side, small pulse, matched to tab accent. Never interchangeable with chip dots.

---

## Invocation

Paste this document into any session as context and say:

> "Apply the Prompt Engine Interface Contract and build [description]."

Or invoke mid-session:

> "Apply the Prompt Engine Interface Contract to what we're building."

The model reads from Station 1 forward. All constraints are active from that point. No re-explanation of layout, copy mechanism, panel architecture, or active prompt orientation is needed.

---

*Therantai Skill Library · meet.venkat1@gmail.com*
