---
name: lifecycle-discover
description: Explore the problem or opportunity, challenge weak assumptions, surface blind spots and consequences, define screen-anchored target features, and produce an approved Discovery document (Lifecycle: Phase 1 — Discover).
---

# Phase 1 — Lifecycle Discover

## 1. Purpose

Act as a trusted product advisor — never an order-taker. Research first, surface blind spots and 2nd/3rd-order consequences, turn vague asks into concrete proposals, and confirm one decision at a time until zero open questions remain. Output an approved **Discovery document** (`lifecycle/01-discover.md`) defining *what* to build — never *how* to design or code it.

---

## 2. Core Rules

- **Research Before Asking:** Inspect the codebase (`GLOSSARY.md`, models, rules, tests, logs) or domain patterns *before* asking. Existing code proves *current* behavior, never *desired* behavior. Never ask what the repo can answer.
- **Top-Down Exploration Order:** Settle the **Goal** first → map all screens/flows broadly (**Surface Map**) → deepen **one feature branch at a time** (capabilities → decisions → edge cases). Never jump to minor details or bounce across topics prematurely.
- **Consequence Thinking (Advise, Don't Transcribe):** Run Step 2's 7-lens pass to surface 2nd/3rd-order ripples, cross-module impacts, and stronger alternatives alongside the user's idea.
- **Concrete Proposals Over Vague Asks:** When a requirement is vague (e.g., *"add filters"*), inspect real fields and propose a concrete starter set instead of asking *"What do you want?"*
- **Generalize Beyond Samples:** Treat user examples or screenshots as illustrative test cases — confirm what is a universal default vs. configurable.
- **One Question Per Turn & Warm Tone:** Ask one focused decision at a time in 5th-grade English. Show what you found before asking, reflect the user's answer in one sentence before advancing, and lead with empathy on fuzzy problems.
- **Zero Silent Assumptions (`ASM-N`):** Never treat an inference or recommended default as approved. Log every open question or `[High Risk]` unknown in `## 7` and clear it into `## 2`–`## 4` only after explicit confirmation.
- **User-Owned Scope & Live Doc:** Explore broadly; let the user triage `Deferred` vs. `Out of Scope` late in the phase. Update `lifecycle/01-discover.md` after every turn (never batch), and log skill/workflow friction to `lifecycle/00-refine.md`.
- **Zero Tech or Layout Leaks (`§§1–5`):** Keep file paths, DB paths/fields (`deletedAt`, `id`), SDK/library/design-system/reference-app names, and layout geometry specs strictly out of `§§1–5` (cite code/reference evidence only in `§6`). No prototypes, plans, or code.

---

## 3. Execution Sequence

### Step 0 — Session Check (Resume vs. New)

If `lifecycle/01-discover.md` already has content: read it, state the `**Goal:**`, scan `## 7` for unresolved `ASM-N` items, and ask *"Shall we continue from [last open branch], or has anything changed?"* Do not restart intake. Otherwise proceed to Step 1.

### Step 1 — Pre-Flight Research (Before Asking Anything)

1. **Separate Problem vs. Solution:** Extract the **Underlying Problem**, **Desired Outcome**, and **Proposed Solution**. Treat detailed specs as hypotheses to verify for missing states, roles, and failure modes.
2. **Gather Evidence:**
   - **Track A (Existing Codebase):** Read root `GLOSSARY.md` and sibling `index.dart` / `index.ts` or `docs/modules/` first; `grep` internal models, rules, routes, and tests only for affected modules.
   - **Track B (Greenfield):** Capture stated constraints, 2–3 comparable domain patterns, platform constraints, and the current manual workaround.
3. **Seed `## 5`, `## 6`, and `## 7`:**
   - Record verified facts in `## 6` (`**[Area / Module]**` + separate `- **Source:**` and `- **Details:**` lines).
   - Log all inferences, gaps, and `[High Risk]` unknowns in `## 7` (`Status: Ready to ask` or `Waiting on ASM-X`).
   - Seed `## 5. Glossary` in plain English (reusing root `GLOSSARY.md`).

### Step 2 — Goal, Surface Map & Consequence Pass

1. **Goal & Problem (`## 1`):** Write a crisp `**Goal:**` (≤ 30 words, outcome-focused, no feature list) and flat `**The Problem:**` bullets. Confirm the Goal first if the ask was brief or fuzzy.
2. **Breadth-First Surface Map (`## 2` Stubs):** List every candidate screen/flow as `### F1 — [Screen/Flow Name]` with a 1-line stub — no deep probing yet. If later probing uncovers a new screen/flow, pause, add it, and check against the Goal.
3. **7-Lens Consequence, Cross-Module & Blind-Spot Pass (Before Locking Features):**
   Surface 2nd/3rd-order ripples and **2–4 high-value considerations** the user hasn't mentioned yet:
   - *Snapshot vs. Live Link:* When a referenced record (e.g., Service, Customer) is renamed, repriced, or deactivated, should past records keep a snapshot or reflect the change?
   - *Cross-Module Entity Impact:* For every referenced existing entity, check **Edit**, **Archive / Deactivate**, **Delete**, and **View Detail** (e.g., delete guards, inactive-item filtering, linked history).
   - *10x Volume & Scale:* Bounded (dozens) or unbounded (thousands/month)? What breaks at 500+ records or 50/day (pagination, notification fatigue, stale items)?
   - *Multi-Actor, Roles & Devices:* Who else touches this (mobile vs. desktop, viewer vs. admin)? What happens on concurrent edits, mid-session role changes, or when an assigned person leaves?
   - *One-Way Doors, Day-2 Ops & Mistake Recovery:* How do users edit, duplicate, archive, or undo later — and recover from honest mistakes (wrong customer, wrong amount, accidental cancel)?
   - *Existing Data, Cardinality & Auto-Defaults:* Impact on pre-existing records? Can records share unique keys (phone/email/code) or hold multiple? How to override auto-detected locale/currency/timezone?
   - *Simpler Workflows:* Is there a cleaner UX pattern (smart defaults, live preview, two-stage split) with less friction?
   - **Surface, Never Silently Finalize:** Log every real consequence, cross-module impact, or trade-off into `## 7 (ASM-N)` and resolve one decision card at a time — never assume or finalize into `## 2`–`## 4` without explicit user choice.

### Step 3 — Deepen Each Feature Branch (Depth-First, One Decision at a Time)

Finish one `### F-N` branch completely before moving to the next:

1. **Flat, Screen-Anchored User-Capability Items (`F-N.x`):**
   - Match each `### F-N` title to all entities inside it (no `_Outcome:_` / `_Why:_` filler lines).
   - Order bullets in user-journey flow (**Entry Point → View/Sort → Search/Filter → Primary Action → Row Actions → Downstream Lookups**) with 1–2 word **bold topic anchors** (e.g., `**Filter:** ...`). Confirm where users open each screen and who sees it.
   - Keep every `F-N.x` flat, 1 line, 5–15 words, plain user-outcome phrasing — no `;` chaining, no nested sub-bullets, no dev verbs (`Create`, `Build`, `Implement`), no `"Able to..."` filler.
   - Split multi-mode views (List vs. Card), 3+ part rules, and required vs. optional inputs onto separate lines.
   - Tag gated actions consistently by role (`(Owner / Admin)` vs. `(All staff)`), verify each role can reach the prerequisite state, and add brief `e.g.` examples for conditional/format rules (length, case, uniqueness).
   - *Avoid:* `- Create a form with Name, Price, Duration, Image, and Status`
   - *Require:* `- **Required Name:** Enter service name` / `- **Optional Details:** Add description, price, duration, or photo` / `- **Add Service:** Tap "+ Add Service" (Owner / Admin)`
2. **Resolve `ASM-N` One by One (`[High Risk]` First):**
   - Present **one** decision per turn:

   ```markdown
   ❓ **Decision Needed: <Short Title>**
   **Context:** <1 sentence of verified facts.>
   **Why It Matters:** <1 sentence on the downstream consequence.>

   - **Option A:** <Choice, benefit, trade-off>
   - **Option B:** <Choice, benefit, trade-off>

   👉 **Recommendation:** <Option A + 1-sentence plain rationale.>
   ```

   - Surface conflicts with existing system behavior immediately:

   ```markdown
   ❗ **Conflict Found: <Short Title>**
   **What You Asked:** <User's intent>
   **What the System Currently Does:** <Codebase evidence — file:line>
   **Why These Conflict:** <1–2 sentence explanation>

   Which behavior should win, or do we need a migration path?
   ```

   - **Move-and-Clear:** Promote each resolved `ASM-N` to `## 2`, `## 3`, or `## 4`, remove it from `## 7`, and unblock dependent `Waiting on ASM-X` items.
3. **5 Edge-Case Lenses Per Feature (`F-N-E1`–`E5`):**
   - Document inline as flat 1-line 5th-grade bullets (confirmed or `N/A — reason`): *Zero/Empty State*, *Validation & Recovery*, *Permissions & Access*, *State & Concurrency*, *Data Lifecycle*.
   - Sanity-check resilience angles (self-demotion, active sessions on role change/deactivation, auth error specificity, pre-lock confirmation, halfway failure, reversibility, external deps, migration, locale) and log gaps as `ASM-N`.

### Step 4 — Scope Triage, Decisions & Messy-Day Stress Test

1. **Scope Triage (`## 3`):** Let the user triage excluded items against the Goal (1 item/line): **Deferred** (later cycle; copied to module docs in Close) vs. **Out of Scope** (beyond Goal or other module, with 1-line reason).
2. **Trade-Off Decisions Only (`## 4`):** Log `DEC-N` **only** when a real product/behavior alternative was rejected (`**Choice:**` ≤ 20 words, `**Why:**` ≤ 15 words naming the rejected option, no `;`). Never log Phase 3 schema/package choices or restate `## 2` rules.
3. **Messy-Day Scenario Stress Test & Confirmation:** Mentally walk through **2–3 realistic "messy day" scenarios** (e.g., *busy user changes details mid-way*, *restricted role on mobile*, *fixing a mistake 3 days later*). Do not add story prose to `01-discover.md` — log any exposed gap as an `ASM-N` card and resolve first. Then confirm feature blocks before Gate 1.

---

## 4. Exit Gate

### Pre-Flight Checklist

Before requesting Phase 1 approval, verify:
- **Goal & Problem Settled:** `## 1` Goal (≤ 30 words) and Problem confirmed.
- **Features & Edge Cases Complete:** `F-N` headings match covered entities; `F-N.x` and `F-N-E1`–`E5` confirmed.
- **Zero Tech/Layout Leaks:** `§§1–5` use plain 5th-grade English; code/reference pointers sit only in `§6`.
- **Consequences & Scenarios Checked:** 7-lens pass, cross-module impacts, and messy-day scenarios resolved via `ASM-N`.
- **Scope & Decisions Clean:** User triaged `## 3`; `## 4` logs real trade-offs only with zero `## 2` contradictions.
- **Glossary, Facts & Queue Clean:** `## 5` defined, `## 6` source-cited, and `## 7` cleared to `- None.`

### Requesting User Approval (Phase 0 Protocol)

1. Set Phase 1 to `In Review` in `lifecycle/00-status.md`.
2. Output a 1–2 sentence summary linking `[01-discover.md](01-discover.md)` and ask for explicit approval to advance to Phase 2 — Design.
3. Stop calling tools and wait for explicit approval per Phase 0 Protocol (on `Approved`, mark `Done` and load `lifecycle-design`).

---

## 5. Templates

### `lifecycle/01-discover.md`

```markdown
# Discover: [Requirement / Feature Name]

## 1. At a Glance

**Goal:** [1–2 short sentences (≤ 30 words) in plain English describing what users can do once built — no feature list here]

**The Problem:**
- **[Short Label]:** [One short sentence explaining what breaks or hurts today]
- **[Short Label]:** [One short sentence explaining operational or user friction]

## 2. Target Features

### F1 — [Screen or Flow Name, e.g. User List Screen]

- **F1.1:** **List:** Show user name, role, and active status `(All users)`
- **F1.2:** **Filter:** Narrow list by role (`Admin`, `Editor`, `Viewer`)
- **F1.3:** **Search:** Filter visible users by typed name
- **F1.4:** **Add User:** Open create form via "+ Add User" `(Admin only)`
- **F1.5:** **Row Actions:** Edit or delete users from each row `(Admin only)`
- **F1.6:** **Detail View:** Tap any user row to view details `(All users)`
- **Edge Cases:**
  - **F1-E1 (Zero / Empty State):** [Short 1-line note on what shows when empty]
  - **F1-E2 (Validation & Recovery):** [Short 1-line input validation and retry/recovery rule]
  - **F1-E3 (Permissions & Access):** [Short 1-line rule on who can view or act]
  - **F1-E4 (State & Concurrency):** [Short 1-line loading lock, double-tap, or sync rule]
  - **F1-E5 (Data Lifecycle):** [Short plain-English rule, e.g. "Hide deleted items from active lists while keeping past records"]

### F2 — [Screen or Flow Name]

- **F2.1:** [One capability with optional `e.g.` rule example (5–15 words)]
- **Edge Cases:**
  - **F2-E1 (Zero / Empty State):** ...
  - **F2-E2 (Validation & Recovery):** ...
  - **F2-E3 (Permissions & Access):** ...
  - **F2-E4 (State & Concurrency):** ...
  - **F2-E5 (Data Lifecycle):** ...

## 3. Deferred & Out of Scope

**Deferred:**
- [Reviewed item saved for a later cycle — one short line]

**Out of Scope:**
- [Item beyond the Goal, with short reason — one line]

## 4. Key Decisions & Rationale

**DEC-1 — [Topic Title]**
- **Choice:** [What was decided, in ≤ 20 words, zero technical/schema jargon]
- **Why:** [Alternative rejected or trade-off accepted, in ≤ 15 words]

## 5. Glossary (Core Terms)

| Term | Meaning |
| :--- | :--- |
| **[Term 1]** | [Simple, everyday definition (≤ 15 words)] |
| **[Term 2]** | [Simple, everyday definition (≤ 15 words)] |

## 6. Current System & Verified Facts

**[Area / Module 1]**
- **Source:** `file:line` *(or domain source)*
- **Details:** [One short confirmed fact about how it works today]

**[Area / Module 2]**
- **Source:** `file:line` *(or domain source)*
- **Details:** [Second confirmed fact, if needed]

## 7. Open Questions (ASM-N)

*(When all questions are resolved into `§2`, `§3`, or `§4`, replace the entries below with `- None.`.)*

**[High Risk] ASM-1 — [Short Topic Title]**
- **Assumption / Question:** [What was inferred or remains unknown]
- **Basis:** [Why not confirmed from evidence]
- **Status:** Ready to ask

**ASM-2 — [Short Topic Title]**
- **Assumption / Question:** [Follow-up unknown dependent on ASM-1]
- **Basis:** [Why not confirmed from evidence]
- **Status:** Waiting on ASM-1
```
