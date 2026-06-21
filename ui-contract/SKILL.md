---
name: ui-contract
description: A living constraint map governing the structural, behavioral, and rendering laws of every HTML engine build. Invoke with /ui-contract or by saying "invoke UI Contract" or "update UI Contract". Triggers when building any new engine, modifying an existing engine's layout, or adding new resolved constraints discovered during builds. Apply all constraints before writing any code. Update cumulatively as new friction is resolved — never re-solve a constraint already in this map.
---

# UI Contract

A living constraint map that governs the structural, behavioral, and rendering laws of every HTML engine build. It is not a style guide — it is a set of resolved constraints, each one earned through real friction. No constraint here is preference. Every constraint here is a problem that was solved and must not be re-solved.

**Invocation:** `/ui-contract` or "invoke UI Contract" or "update UI Contract"

When invoked before a build — read this file in full and apply every constraint before writing a single line of code.

When invoked for an update — read this file first, then add, modify, or remove the specified constraint, then confirm what changed.

---

## Priority Hierarchy

When constraints conflict across sources, this order governs:

1. **Project system prompt** — highest. An explicit instruction in the project overrides the UI Contract for that build. The override applies only to the specific point named, not globally.
2. **UI Contract** — second. Applies to all builds by default when the project instruction is silent on a constraint.
3. **Memory standing mandates** — third. Apply when neither project nor contract addresses the point.

**Hybrid HTML Engine Architect project deference:** The Hybrid Engine Architect project instructions take precedence on API routing, provider selector structure, palette variables, engine taxonomy, trigger protocol, and build order sequence. UI Contract governs layout, rendering, copy behavior, and visibility behavior within those structures. They are two layers of the same architecture — not competing documents.

**Exploration-Hybrid HTML Engine Architect project deference:** This is a sibling project to the Hybrid Engine Architect — same full build architecture, same deference hierarchy, same constraint application. It additionally wraps every build in an EXPLORATION gate that holds all build triggers dormant until `FORGE IT` is emitted. The UI Contract is invoked at the moment `FORGE IT` releases the gate, before any code is written. All constraints apply identically to builds in this project.

**VESSEL project deference (Verbatim System-Prompt to Standalone HTML Caster):** VESSEL owns only its core caster identity — the Prime Directive (system prompt is sealed cargo, poured verbatim), the 3-Layer Intake contract, the sealed embedding pattern, and the one-question rule. All layout, rendering, copy, visibility, header, settings, and provider behavior defers entirely to the UI Contract. VESSEL builds are hybrid by definition and apply Constraint 12 (context-aware provider default) on every cast.

**Dual Pipeline project deference:** Dual Pipeline contributes three domain-specific constraints that survive its merger into the hybrid architecture: (1) provider list — Groq (llama-3.3-70b-versatile), OpenAI, Gemini, LM Studio; (2) localStorage key convention — prefixed `hek_{provider}`; (3) JS safety rules — no template literals for system prompt assembly, IIFE wrapping on complex initialization, async/await with try/catch on all LLM calls. All structural, layout, rendering, and output behavior defers entirely to the UI Contract. The two-output pipeline mandate is retired — every engine is hybrid by definition.

**Conflict protocol:** If a project instruction implies a layout or behavior that structurally conflicts with a UI Contract constraint — without explicitly naming the override — flag the conflict before building and ask which takes precedence. Never silently pick one.

**Override marking:** When writing a project system prompt that intentionally overrides a UI Contract constraint, name it explicitly. Unnamed implications do not constitute overrides — the contract applies.

---

## Invocation Sequence for Every New Engine Build

```
Step 1 — Receive system prompt / cognitive architecture from user
Step 2 — Invoke UI Contract (read this file, load all constraints)
Step 3 — Clarify intent, layout, what-renders-where before writing code
Step 4 — Build: standalone HTML first → artifact by subtraction
```

Never begin writing code before Step 3 is complete. Never skip Step 2.

---

## Cognitive Identity Law (Ligament 2 — Ecosystem Integration)

Every engine build must carry a declared cognitive identity before the build closes. This is not a feature of the vessel — it is a law of the engine.

**The declaration:** One sentence, written into the system prompt or confirmed at Step 3, naming:
- The single epistemic operation this engine performs
- What would be absent from the practitioner's work if this engine did not exist

**Form:** `This engine [verb]s [what] so that [who] can [transformation].`

**Enforcement:** If the engine cannot answer this declaration, the build does not close. The identity question is held open until answered. A vessel with no declared engine identity is structurally incomplete — regardless of whether it renders correctly, passes all other constraints, and looks finished.

**This is not a UI element.** The declaration does not appear in the interface. It lives in the system prompt and in the session record. It is the gravity that makes every other build decision coherent in retrospect.

---

## Constraint Map

### 01 — Panel Layout

The side panel is always a **collapsible overlay**, never a static sidebar.

- Closed by default on load
- Toggled by a `☰` button in the header (left side, near engine name) — sits inside Zone B of the header contract
- Slides in from the left as a fixed overlay above the canvas
- A semi-transparent backdrop renders behind the open panel; clicking the backdrop closes the panel
- Clicking any navigation item inside the panel also closes it
- The canvas owns **100% width at all times** — the panel never compresses it
- Implementation: `position: fixed`, `transform: translateX(-100%)` closed, `translateX(0)` open, `transition: 0.25s ease`
- The overlay wrapper carries a `z-index` above the canvas but below the gear drawer

**Never use:** `width: 240px; flex-shrink: 0` on a nav inside the main flex row. That pattern eats canvas space and is the root of every panel layout complaint.

---

### 02 — Markdown Rendering

All AI output is rendered via **`innerHTML` with a markdown parser**, never via `textContent` with `white-space: pre-wrap`.

**Required conversions:**
- `**text**` → `<strong>`
- `*text*` or `_text_` → `<em>`
- `***text***` → `<strong><em>`
- `# Heading` / `## Heading` / `### Heading` → styled h1 / h2 / h3
- `- item` or `* item` → `<li>` wrapped in `<ul>`
- `1. item` → `<li>` wrapped in `<ol>`
- backtick code backtick → `<code>` with surface background
- `---` → `<hr>`
- Double line breaks → paragraph breaks
- Single line breaks → `<br>`

**Streaming behavior:** Markdown renders incrementally on each chunk. The onChunk callback writes `innerHTML = renderMarkdown(accumulated)`, not `textContent = accumulated`.

**Never:** Stream raw text and render markdown only on completion — user sees asterisks mid-stream.

**HTML entity safety:** Always escape `&`, `<`, `>` before applying markdown patterns.

---

### 03 — Output Width

Text output containers use **80–90% of window width**.

- No narrow `max-width` on `.canvas`, `.stage-output`, or any primary content body
- This extends and reinforces the project instruction ban on `max-width: 62ch` — apply to all width constraints, not just character-width ones
- Minimal left/right padding on the canvas — `1.5rem` maximum
- Content spans the full canvas width minus padding
- Always use `width: 100%; word-break: break-word;` on output containers

**Never:** Wrap output in a centered column with `max-width: 700px` or any fixed pixel width.

---

### 04 — Universal Copy Button

Multi-stage engines use a **single universal copy button**, not per-card copy buttons.

- Positioned in the header or immediately above the stage cards
- Reads the outputs object — concatenates all stage outputs in sequence
- Each stage separated by a labeled divider: `\n\n— Stage 01: [Stage Name] —\n\n`
- Result: one clean document, all stages labeled in order, ready to paste into Google Docs
- Per-card copy buttons added only when single-stage extraction is a primary workflow need
- All copy buttons use the context-aware pattern from Constraint 05 — never raw clipboard calls

---

### 05 — Context-Aware Copy Pattern

Copy behavior is determined at runtime by execution context. This applies to every copy button in every engine — universal or per-card.

**Detection:**
```javascript
const isArtifact = window.self !== window.top;
```

**Standalone HTML (local file / external host — isArtifact === false):**
```javascript
navigator.clipboard.writeText(text).then(() => {
  btn.textContent = '✓ Copied';
  setTimeout(() => { btn.textContent = originalLabel; }, 1800);
});
```

**Artifact sandbox (claude.ai iframe — isArtifact === true):**
```javascript
const el = document.createElement('div');
el.style.cssText = 'position:fixed;left:-9999px;top:0;white-space:pre-wrap;';
el.textContent = text;
document.body.appendChild(el);
const range = document.createRange();
range.selectNodeContents(el);
const sel = window.getSelection();
sel.removeAllRanges();
sel.addRange(range);
document.body.removeChild(el);
btn.textContent = '⌨ Press Ctrl+C to copy';
setTimeout(() => { btn.textContent = originalLabel; }, 3000);
```

**Never:** Use `navigator.clipboard.writeText()` without the context check. It fails silently in the artifact sandbox and the user believes the button is broken.

---

### 06 — Settings Gear Drawer

- Compact panel, slides in from the **right side**
- Fixed position, `top: [header height]`, `right: 0`, `bottom: 0`, `width: 320px`
- `transform: translateX(100%)` closed, `translateX(0)` open
- A backdrop overlay closes it on click
- Stores all values to `localStorage` on Save — prefix `hek_{provider}` per project instruction standard
- Shows unmistakable confirmation on Save — button text changes to "✓ Saved", reverts after 1.5s
- Auto-closes after Save
- Claude row shows "No key needed — platform routes natively" (read-only, muted)
- LM Studio row shows URL input, not key input
- Never a full-page settings view

---

### 07 — Header Contract

Every engine header follows the Zone A / B / C structure:

```
Zone A (left)          Zone B (center-right)                    Zone C (far right)
[Engine Name] [Badge]  [☰ Nav Toggle] [Provider Selector] [⚙]  [Crafted by        ]
                                                                [meet.venkat1@gmail.com]
```

**Zone A:** Engine name + optional badge/tag. Left-anchored.

**Zone B:** Navigation toggle (☰) + provider selector + gear icon. Grouped center-right.

**Zone C — Maker's mark** — fixed top-rightmost position, every engine, every build, without being asked:
- Line 1: `Crafted by` — plain text, `0.72rem`, `var(--text-muted)`
- Line 2: `meet.venkat1@gmail.com` as clickable `mailto:` link — `0.72rem`, `var(--text-muted)`
- Rendered as a stacked two-line block (`display: flex; flex-direction: column; align-items: flex-end`)
- Never inline — the single-line format eats horizontal space

**Footer:** Removed entirely from all builds. No footer attribution of any kind.

**Never:** Omit the maker's mark. Never render Zone C as a single inline line. Never move Zone C to center or left. Never add a footer.

---

### 08 — Visibility Contract

`display: none` on event-wired interactive elements is fragile — it can cause click-handler failures on re-show.

**Use instead:**
```css
/* hide */
visibility: hidden;
pointer-events: none;

/* show */
visibility: visible;
pointer-events: all;
```

Exception: purely decorative elements with no event listeners may use `display: none` safely.

---

### 09 — Sticky/Scroll Contract

`position: sticky` inside `overflow: scroll` or `overflow: auto` intercepts clicks beneath it, creating invisible dead zones.

**Rule:** Interactive elements inside scrolling containers must use always-in-DOM flat-flow positioning. Never rely on `position: sticky` for elements that need to receive or pass through click events inside a scroll container.

---

### 10 — Build Sequence

Within the **Hybrid Engine Architect** and **Exploration-Hybrid Engine Architect** projects, the project instruction build order (steps 1–9) governs the construction sequence. The UI Contract wraps that sequence with these mandatory gates:

```
BEFORE step 1 — Invoke UI Contract. Read and load all constraints.
BEFORE step 1 — Clarify intent, layout, what-renders-where if anything is ambiguous.
DURING step 2 — Apply Constraint 03 (output width) and Constraint 08 (visibility) to all CSS.
DURING step 6 — Apply Constraint 01 (panel layout) and Constraint 02 (markdown rendering).
DURING step 6 — Wire all copy buttons through Constraint 05 (context-aware copy).
AFTER  step 9 — Verify maker's mark (Zone C) is present per Constraint 07. No footer check needed.
```

**Exploration-Hybrid specific:** The UI Contract is invoked as Step 0 of the FORGE IT release sequence — before any build trigger re-arms. The gate does not weaken the build; the contract applies in full.

Outside both Hybrid projects, the standalone build sequence is:
1. Clarify before building
2. System prompt first — the soul before the vessel
3. Standalone HTML with all UI Contract constraints applied
4. Artifact by subtraction — never artifact-first

---

### 11 — Hybrid Engine Copy Rule

Engines functioning as both artifact and standalone carry the context-aware copy pattern (Constraint 05) in every copy function. The context detector handles the runtime switch automatically. Both paths are always present in the code regardless of which build target is being tested.

This is non-negotiable for all engines produced — every engine is by definition hybrid.

---

### 12 — Context-Aware Provider Default

Every hybrid engine detects its runtime environment on load and sets the provider selector default accordingly. Never hardcode Claude as the default unconditionally.

```javascript
const isArtifact = window.self !== window.top;
const defaultProvider = isArtifact ? 'claude' : 'groq';
document.getElementById('providerSelect').value = defaultProvider;
```

**Inside claude.ai (artifact iframe — isArtifact === true):**
Defaults to `claude` — platform proxies the call, no key needed, silent.

**Opened as local file / external host (isArtifact === false):**
Defaults to `groq` — llama-3.3-70b-versatile. Key read from `localStorage` under `hek_groq`.

**Rationale:** A standalone file defaulting to Claude Native is useless without a key and forces manual switching every session. Groq with a stored key is immediately functional. The artifact always gets Claude Native. Both contexts get the right default without user intervention.

**Warning banner logic follows the same detection:**
- Artifact + Claude selected: no banner, no key field shown
- Standalone + Groq + no key stored: show orange warning banner
- Standalone + Groq + key stored: no banner

**Never:** Set `<option value="claude" selected>` unconditionally in the HTML. The `selected` attribute in markup is overridden by the JS default-setter on load — always set the default programmatically after DOM load.

**Artifact model string:** `claude-sonnet-4-6` — the only string the claude.ai platform proxy recognizes for zero-key artifact calls. Never use date-suffixed strings like `claude-sonnet-4-20250514`.

---

### 13 — Streaming Finalization: Three-Layer Safety Pattern

The artifact sandbox does not reliably fire `chunk.done` on stream completion. UI elements that unlock after streaming (buttons, export controls, status indicators) must use a three-layer finalization pattern — never rely on `chunk.done` alone.

```javascript
let done = false;
let idleTimer = null;
const IDLE_TIMEOUT = 3000;      // 3s silence after last chunk
const HARD_TIMEOUT = 15000;     // 15s absolute ceiling

function finalize() {
  if (done) return;
  done = true;
  clearTimeout(idleTimer);
  // unlock UI elements here
}

// Layer 1 — [DONE] SSE token (most reliable signal)
if (data === '[DONE]') { finalize(); return; }

// Layer 2 — chunk.done (fires on clean stream close)
if (chunk.done) { finalize(); return; }

// Layer 3 — idle timer (reset on every received chunk)
clearTimeout(idleTimer);
idleTimer = setTimeout(finalize, IDLE_TIMEOUT);

// Hard timeout (set once before fetch)
setTimeout(finalize, HARD_TIMEOUT);
```

**Four layers total:**
1. `[DONE]` SSE token — primary, most reliable
2. `chunk.done` — secondary, fires on clean close
3. 3-second idle timer — resets on every chunk, fires on silence
4. 15-second global hard timeout — absolute ceiling regardless

**`done` flag** prevents double-finalization when multiple paths fire simultaneously.

**Never:** Rely on `chunk.done` alone. It fails silently in the artifact sandbox and leaves the UI permanently locked in a generating state.

---

### 15 — Export Contract: Hybrid vs Standalone

**Hybrid engines (artifact + standalone — universal default):**

Export paths are:
1. **`.txt` download** — `Blob + URL.createObjectURL`, always works, no clipboard, no sandbox restriction
2. **Copy button** — context-aware per Constraint 05 (artifact → Ctrl+C nudge, standalone → `navigator.clipboard`)

Google Drive write is **architecturally excluded** from hybrid engines. The artifact iframe cannot reach Drive MCP or any external OAuth flow. The standalone path of a hybrid engine does not add Drive write either — the hybrid contract is artifact-first, and Drive write would create a behavioral split that violates the one-build principle.

**Never:** Wire Drive append or Google Docs API calls into a hybrid engine, even in the standalone path.

**Standalone-only engines (explicitly requested, non-hybrid):**

Additional export paths available:
- **File System Access API** — read/write directly to a user-selected local file. User opens a `.txt` or `.md` file via native file picker, engine reads and displays it, AI augments via Groq, Save writes back to the same file in place. Sequential document editing across sessions. Chrome and Edge only.
- **Google Docs API write** — user supplies OAuth token in settings drawer, engine appends generated content to a named Google Doc. Requires explicit user credential setup.

File System Access API is the preferred standalone document-editing path — no credentials, no OAuth, no server. Works for sequential AI-augmented document editing as a native local workflow.

---

### 18 — Sandwich Layout Law + Provider Dot Standard

#### 18A — Sandwich Layout Law

Every conversational engine uses the three-layer fixed layout. This is the most structurally significant constraint in the contract — it governs the entire spatial architecture of every engine.

```
┌─────────────────────────────────────┐  ← Fixed header (Zone A / B / C)
│  Engine Name  [● Provider ▾] [⚙]  [Crafted by / email]  │     position: fixed, top: 0
├─────────────────────────────────────┤
│                                     │
│   Output area — scrolls freely      │  ← Scrolling middle
│   between the two fixed layers      │     overflow-y: auto
│   No max-height, no truncation      │     height: calc(100vh - headerH - inputH)
│                                     │
├─────────────────────────────────────┤
│  [  Input textarea              ] [Run]  │  ← Fixed input bar
└─────────────────────────────────────┘     position: fixed, bottom: 0
```

**Implementation:**

```css
body { margin: 0; overflow: hidden; }

.header {
  position: fixed;
  top: 0; left: 0; right: 0;
  height: 48px;
  z-index: 100;
}

.output-area {
  position: fixed;
  top: 48px;        /* = header height */
  bottom: 64px;     /* = input bar height */
  left: 0; right: 0;
  overflow-y: auto;
  padding: 1.5rem;
}

.input-bar {
  position: fixed;
  bottom: 0; left: 0; right: 0;
  height: 64px;
  z-index: 100;
}
```

**The law:** Header is always visible. Input bar is always visible. Output scrolls freely between them. The user never loses access to the input regardless of output length.

**Failure mode this prevents:** Input bar drifting into document flow. On short outputs it looks fine. On long outputs it scrolls off screen. User must scroll past all generated content just to type again. This is the most common layout failure in engine builds and it is prevented entirely by this constraint.

**Canvas width within the sandwich:** The output area and input bar both respect Constraint 03 — content at 80–90% window width, centered, `1.5rem` max padding each side. The fixed layers span full viewport width as containers; content inside them is width-constrained.

**Never:** Use `position: relative` or document flow for the header or input bar. Never use `min-height: 100vh` on a scrolling container — it breaks the sandwich by allowing the page itself to scroll rather than the output layer.

---

#### 18B — Provider Dot Standard

The active provider is always indicated by a colored dot inside the provider selector in Zone B. The dot lives within the dropdown element itself — never externalized as chips, pills, or a separate button row.

**Dot color assignments (fixed, non-negotiable):**
- 🟢 Groq — `#22c55e`
- 🟡 LM Studio — `#eab308`
- 🔴 Claude / Anthropic — `#ef4444`
- 🔵 OpenAI — `#3b82f6`
- 🟣 Gemini — `#a855f7`

**Implementation pattern:**

```html
<div class="provider-selector">
  <span class="provider-dot" id="providerDot"></span>
  <select id="providerSelect" onchange="updateProviderDot()">
    <option value="groq">Groq · llama-3.3-70b</option>
    <option value="lmstudio">LM Studio · Local</option>
    <option value="claude">Claude · Anthropic</option>
    <option value="openai">OpenAI · GPT-4o</option>
    <option value="gemini">Gemini · Google</option>
  </select>
</div>
```

```javascript
const DOT_COLORS = {
  groq: '#22c55e',
  lmstudio: '#eab308',
  claude: '#ef4444',
  openai: '#3b82f6',
  gemini: '#a855f7'
};

function updateProviderDot() {
  const provider = document.getElementById('providerSelect').value;
  document.getElementById('providerDot').style.background = DOT_COLORS[provider];
}
```

The dot updates instantly on every provider switch — no page reload, no delay. It is the primary visual signal of the active routing path, legible at a glance without reading the dropdown text.

**Never:** Render the provider list as external chips, horizontal button rows, or separate toggle groups. The selector is a single compact element in Zone B. The dot is inside it.

---

## Update Protocol

When invoked for an update:
1. Read this file in full
2. Add, modify, or remove the specified constraint
3. Confirm what changed — constraint number, before and after
4. Assign new constraints the next sequential number. Never renumber existing constraints.
5. Produce updated SKILL.md file for download and re-upload to skills directory.

---

## Living Constraint Log

| # | Constraint | Source | Status |
|---|---|---|---|
| 01 | Collapsible overlay panel | Osho Engine retrofit, June 2026 | Active |
| 02 | Markdown rendering via innerHTML | Osho Engine retrofit, June 2026 | Active |
| 03 | Output width 80-90% + no fixed-width containers | Standing mandate + project alignment | Active |
| 04 | Universal copy button | Session June 2026 | Active |
| 05 | Context-aware copy pattern | Session June 2026 | Active |
| 06 | Settings gear drawer | Standing mandate | Active |
| 07 | Header Zone A/B/C + stacked maker's mark (Zone C only, no footer) | Updated June 14 2026 — footer removed, Zone C stacked | Active |
| 08 | Visibility contract | Standing mandate | Active |
| 09 | Sticky/scroll contract | Standing mandate | Active |
| 10 | Build sequence + mandatory gates | Session June 2026 — updated for Exploration-Hybrid | Active |
| 11 | Hybrid engine copy rule — all engines hybrid | Session June 2026 — scope expanded | Active |
| 12 | Context-aware provider default (artifact→Claude/claude-sonnet-4-6, standalone→Groq) | Updated June 14 2026 — model string pinned | Active |
| 13 | Streaming finalization three-layer safety pattern | Session Debrief Engine session, June 2026 | Active |
| 14 | [Reserved — moved to typography skill] | — | Inactive |
| 15 | Export contract: hybrid copy+txt only, standalone adds FileSystem API | Session June 2026 | Active |
| 16 | [Reserved — moved to browser-injection skill] | — | Inactive |
| 17 | [Reserved — moved to browser-injection skill] | — | Inactive |
| 18 | Sandwich layout law (fixed header + fixed input bar + scrolling output) + provider dot standard (dot inside dropdown, never external chips) | Atmospheric Engine Standard fusion, June 14 2026 | Active |
| 19 | Cognitive Identity Law — every engine build must carry a declared epistemic operation before the build closes | Ecosystem Integration, June 2026 | Active |
