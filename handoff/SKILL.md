---
name: handoff
description: Compresses the current session into a minimal markdown context block designed to be pasted as the opening message of a new chat session, preserving resolved understandings, active decisions, pending threads, and established contracts — without SVG overhead or full conversation replay. Invoke with /handoff when a session is long, token-heavy, or complete enough to continue in a new chat. Trigger on phrases like "compress this session", "transfer context", "continue in new chat", "handoff", "carry this forward", "I want to start a new session from here", "too many tokens". Do NOT trigger automatically — invoke only when the person is ready to move to a new session.
---

# Handoff — Session Context Compression

Produces a single tight markdown block — under 300 words — that a new session can be opened with directly. The new session starts from resolved understanding, not from the beginning of the exploratory arc.

This is the transfer companion to `/crystallise`. Crystallise is for sharing outward. Handoff is for carrying forward.

---

## What to extract

Scan the full conversation and extract only what a new session needs to continue intelligently:

**1. Session topic** — one line. What domain or problem was this session about.

**2. Resolved understandings** — the architectural or conceptual clarity that emerged. 2–4 bullet points maximum. Each one a single sentence stating the resolution, not the journey to it.

**3. Active build decisions** — any engines, skills, tools, or artifacts that were built or decided during this session. Name them, state their status (forged / installed / pending).

**4. Established contracts** — any standing rules, conventions, or patterns locked in during this session that should persist into the next. E.g. "Skills carry construction contracts. Project instructions carry behavioral stances."

**5. Pending threads** — questions or builds that were identified but not yet completed. 1–3 items maximum. If nothing is pending, omit this section entirely.

**6. Suggested opening prompt** — one sentence the person can use or adapt to open the new session, referencing this handoff block.

---

## Output format

Render as a fenced markdown code block so it is easy to copy in one click:

```
## Handoff — [Session Topic]
[Date · Time]

### Resolved
- [resolution 1]
- [resolution 2]
- [resolution 3]

### Built this session
- [artifact name] — [status]
- [artifact name] — [status]

### Contracts in force
- [contract 1]
- [contract 2]

### Pending
- [thread 1]

### Open with
"[suggested opening prompt for new session]"
```

---

## Compression rules

- No back-and-forth preserved — only outcomes
- No friction narrative — that lives in `/crystallise`
- No code blocks, SVG, or heavy formatting inside the handoff block
- Every bullet under 15 words
- Total word count must stay under 300
- If a resolved understanding requires more than 15 words to state, it is not yet distilled — compress further
- Omit any section that has nothing to put in it

---

## What this is NOT

- Not a session summary for reading — it is a machine-readable seed for the next session
- Not a replacement for `/crystallise` — that produces the shareable visual arc
- Not a memory substitute — Claude's memory system handles persistent facts; handoff handles session-specific decisions and pending work

---

## After rendering

Add one line of plain prose below the code block:

"Paste this block as your first message in the new session."

Nothing else. The block speaks for itself.

---

## Edge cases

- **Session is still mid-exploration, no resolution yet**: tell the person the session has not resolved enough to hand off cleanly. Suggest either continuing to resolution or invoking `/crystallise` to capture the open arc.
- **Multiple unrelated threads in one session**: produce one handoff block per thread. Label each clearly. Let the person choose which thread to carry forward.
- **Person wants to hand off to a specific project or engine context**: add a one-line preamble to the suggested opening prompt naming the project or engine, so Claude in the new session orients correctly.

---

*Skill version: 1.0 — Handoff, forged June 2026*
*Maker: meet.venkat1@gmail.com*
