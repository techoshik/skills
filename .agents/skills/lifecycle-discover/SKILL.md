---
name: lifecycle-discover
description: Explore the problem or opportunity, challenge weak assumptions, surface blind spots and consequences, define screen-anchored target features, and produce an approved Discovery document (Lifecycle: Phase 1 — Discover).
---

# Phase 1 — Lifecycle Discover

## 1. Purpose

> **Core Mental Model:** Every user request is a starting signal, never a complete specification. Act as a trusted product advisor — not an order-taker. Research first, surface blind spots and downstream consequences the user has not yet seen, turn vague asks into concrete proposals, and confirm one decision at a time until zero open questions remain.

The output is an approved **Discovery document** (`lifecycle/01-discover.md`) defining *what* to build (goal, screen-anchored features, edge cases, scope, trade-off decisions, glossary, and evidence) — never *how* to design or code it.

---

## 2. Core Rules

- **Research Before Asking (Zero Guesswork):** Search the codebase (entities, policies, tests, logs, root `GLOSSARY.md`) or research domain patterns (for greenfield) *before* asking the user anything. Existing code proves *current behavior*, never *desired behavior*. Never ask a question the repo can answer.
- **Advise, Don't Just Order-Take (Consequence Thinking):** Never blindly transcribe a proposed solution. Play the user's idea forward 6 months to spot hidden operational burden, data-model traps, or UX fragility. Warn plainly about consequences and propose stronger alternatives alongside their idea.
- **Turn Weak Requirements Into Concrete Proposals:** When a requirement is vague (e.g. *"add filters"* or *"make it customizable"*), never ask an open-ended *"What do you want?"* Inspect the codebase's real fields and propose a concrete starter set for the user to confirm or tweak in one turn.
- **Generalize Beyond Sample Artifacts:** Treat user-provided examples, screenshots, or sample files as *illustrative test cases*, not hardcoded domain constraints. Confirm what is a universal default vs. a per-item configurable setting.
- **One Question Per Turn & Warm Collaborative Tone:** Ask one focused decision at a time in plain, 5th-grade English (zero corporate/technical jargon). Briefly show what you found before asking, reflect the user's answer back in one sentence before advancing, and lead with empathy on fuzzy or frustrating problems.
- **Zero Silent Assumptions (`ASM-N` Queue):** Never treat an unconfirmed inference or a recommended default as an approved requirement. Log every unconfirmed assumption, gap, or `[High Risk]` unknown in `## 7. Open Questions (ASM-N)` and clear each item into `## 2`, `## 3`, or `## 4` once explicitly decided.
- **User-Owned Scope & Live Document:** Explore broadly without filtering early; let the user own all `Deferred` vs. `Out of Scope` triage late in the phase. Update `lifecycle/01-discover.md` in place after every turn (never batch updates), and immediately append any skill/workflow friction to `lifecycle/refine.md`.
- **Strict Phase Boundaries (Zero Tech or Layout Leaks in `§§1–5`):** Define *what* users need in 5th-grade English — never *how* to code or lay it out. Keep file paths, DB paths/fields (`deletedAt`, `id`), SDK/library names, internal/sibling repo or reference-app names, design-system names, and exact UI placement specs (e.g. "half-height image", "place X first") out of `§§1–5`; cite code and reference-app evidence strictly in `§6`. No prototypes (Phase 2), task plans (Phase 3), or code/tests (Phase 4).

---

## 3. Execution Sequence

Follow these steps strictly in order:

### Step 0 — Session Check (Resume vs. New)

Check whether `lifecycle/01-discover.md` already exists with content:
- **If resuming:** Read the file as your working map. State the `**Goal:**` aloud in chat, scan `## 7. Open Questions (ASM-N)` for unresolved `ASM-N` items, and ask: *"Shall we continue from [last open branch], or has anything changed since we last spoke?"* Do not restart intake.
- **If new:** Proceed to Step 1.

### Step 1 — Pre-Flight Research (Before Asking Anything)

1. **Classify Request & Separate Problem vs. Solution:**
   - Separate the **Underlying Problem** (what hurts), **Desired Outcome** (what becomes true), and **Proposed Solution** (the user's suggested mechanism).
   - *Brief/fuzzy:* Identify the core missing context for Step 2.
   - *Detailed spec:* Treat it as a hypothesis to verify — check for missing states, roles, and failure modes.
2. **Gather Evidence (Two Tracks):**
   - **Track A — Existing Codebase:** Read root `GLOSSARY.md` (if present) and sibling `index.dart` / `index.ts` boundary or `docs/modules/` files first (saving tokens); `grep` internal models, rules, routes, and tests only for modules directly affected by the request.
   - **Track B — Greenfield (No Codebase):** Extract stated user constraints, identify 2–3 comparable domain patterns, note implicit industry/platform constraints, and document the current manual workaround or status quo (never leave current system blank).
3. **Populate `## 6` & `## 7`, and Seed `## 5. Glossary`:**
   - Record verified facts in `## 6. Current System & Verified Facts` using the multi-line block (`**[Area / Module]**` heading, then `- **Source:**` and `- **Details:**` on separate lines).
   - Log all unconfirmed inferences, gaps, and `[High Risk]` unknowns (security, permissions, data integrity, UX blockers) in `## 7. Open Questions (ASM-N)` with `Status: Ready to ask` or `Waiting on ASM-X`.
   - Seed `## 5. Glossary (Core Terms)` with key domain terms in plain English (reusing `GLOSSARY.md` where available).

### Step 2 — Confirm Goal, Surface Map & "Broader Picture" Pass

1. **Name the Goal & Problem (`## 1. At a Glance`):**
   - Write a crisp 1–2 sentence `**Goal:**` (**≤ 30 words**, outcome-focused, zero feature lists) and flat bullets under `**The Problem:**`.
   - If the request was brief or fuzzy, confirm this `**Goal:**` with the user before going deeper. Every later scope decision is tested against it.
2. **Breadth-First Surface Map (`## 2. Target Features` Stubs):**
   - Fan out across the entire problem space and list every candidate screen or user flow as a stub heading (`### F1 — [Screen/Flow Name]`) with a 1-line description — no deep probing yet.
   - If later probing uncovers a new screen/flow, pause, add it to the surface map, and check it against the Goal.
3. **Proactive "Broader Picture" & Consequence Pass (Before Locking Features):**
   - **Consequence & Ripple Check:** Evaluate the user's proposed approach 6 months out. If it risks repetitive manual work, rigid/unsearchable data models, or fragile UX for non-technical users, flag the consequence plainly and offer a better alternative.
   - **Blind-Spot Scan:** Proactively surface **2–4 high-value considerations the user hasn't mentioned yet**, checking:
     - *Day-2 Operations:* How will users edit, duplicate, archive, or undo this later?
     - *Other Roles & Devices:* Who else touches this (viewer vs. editor vs. admin, mobile vs. desktop)?
     - *Existing Data & Migration:* What happens to records that already exist before this ships?
     - *Cardinality & Lookup Keys:* When a record has a unique or identifying field (e.g., phone, email, code), check both directions: can multiple records share one key, and can one record have multiple keys (with one marked primary)?
     - *Scale & Growth:* Check whether a list will stay bounded (dozens/hundreds, e.g., staff or services) or grow unboundedly over time (thousands of walk-ins, bookings, or invoices), so downstream architecture plans for pagination and fast lookups.
     - *Auto-Defaults & Environment:* If a setting is auto-detected (e.g. currency, locale, timezone) or relies on web media/permissions, how do users override or recover if it is wrong?
     - *Simpler Workflows:* Is there a cleaner UX pattern (smart defaults, live preview, two-stage split) that achieves the same goal with less friction?

### Step 3 — Deepen Each Feature Branch (Depth-First, One Decision at a Time)

Work through one feature branch completely (`### F1` → `### F2`) before moving to the next (no random topic jumping; note cross-feature dependencies if a branch affects a shared entity):

1. **Write Screen-Anchored, Flat User-Capability Items (`F-N.x`):**
   - Anchor each `### F-N` heading to the exact screen(s) or flow covered inside its `F-N.x` bullets (e.g. name it `### F4 — Catalog Detail...` if it covers both services and categories) — no extra `_Outcome:_` or `_Why:_` filler lines beneath headings.
   - Order `F-N.x` bullets in natural user-journey flow (**Entry Point / Open → View/Sort → Search/Filter → Primary Action → Row Actions → Downstream Lookups**) and start distinct capabilities with a 1–2 word **bold topic anchor** (e.g. `**Filter:** ...`, `**View Toggle:** ...`) for instant scanning without adding sub-sections. Always confirm where users open the screen/flow and who sees the entry point.
   - Write `F-N.x` items as a **strictly flat** 1-line list in **user-capability / outcome phrasing** (**5–15 words each, one capability per line, zero `;` chaining, zero nested sub-bullets, zero corporate or code jargon**). Never use developer task verbs (`Create`, `Build`, `Implement`) or repeated `"Able to..."` filler.
   - Split multi-mode displays (List vs. Card view), 3+ part rules, and required vs. optional inputs into separate lines. Tag gated actions consistently by role (`(Owner / Admin)` vs. `(All staff)`), verify every tagged role can actually reach that prerequisite state (e.g., an `Admin` cannot set an initial Business Code if `Admin` sign-in depends on it), and add a brief `e.g.` inline example on conditional rules (including format, length, and case-sensitivity rules for codes, usernames, or passwords, e.g., `e.g. same name allowed in different categories, blocked in same set`).
   - *Avoid:* `- Create a form with Name, Price, Duration, Image, and Status` / `- Show card with top half-height image`
   - *Require:* `- **View Toggle:** Switch between compact list and card views` / `- **Required Name:** Enter service name` / `- **Optional Details:** Add description, price, duration, or photo` / `- **Add Service:** Tap "+ Add Service" (Owner / Admin)`
2. **Resolve Open Questions One by One (Prioritize `[High Risk]` First):**
   - Present **one** decision per turn using this card (always include **Why It Matters** so the user sees the real consequence):

   ```markdown
   ❓ **Decision Needed: <Short Title>**
   **Context:** <1 sentence of verified facts from codebase/research.>
   **Why It Matters:** <1 sentence on the downstream consequence or what gets locked in.>

   - **Option A:** <Concrete choice, benefit, and trade-off>
   - **Option B:** <Concrete choice, benefit, and trade-off>

   👉 **Recommendation:** <Option A + 1-sentence plain-English rationale.>
   ```

   - **Contradiction Surfacing:** If user intent conflicts with existing system behavior, pause and surface it immediately:

   ```markdown
   ❗ **Conflict Found: <Short Title>**
   **What You Asked:** <User's intent>
   **What the System Currently Does:** <Codebase evidence — file:line>
   **Why These Conflict:** <1–2 sentence explanation>

   Which behavior should win, or do we need a migration path?
   ```

   - **Move-and-Clear + Unblock:** After every resolved `ASM-N`, promote it to `## 2`, `## 3`, or `## 4`, **remove** it from `## 7. Open Questions (ASM-N)`, and immediately mark any newly unblocked `Waiting on ASM-X` items as `Ready to ask`.
3. **Cover All 5 Edge-Case Lenses Inline Per Feature (`F-N-E1`–`F-N-E5`):**
   - Document all 5 lenses directly under each feature as **flat 1-line bullets in plain 5th-grade English** (zero `;` chaining, zero DB/code field names): *Zero/Empty State*, *Validation & Recovery*, *Permissions & Access*, *State & Concurrency*, and *Data Lifecycle* (each confirmed or marked `N/A — reason`).
   - Internally sanity-check relevant resilience angles (role/self boundaries including self-demotion, active-session handling on deactivation/role change, auth error specificity, pre-lock edit/confirmation before permanent lock-in, halfway failure, reversibility, external dependencies, rollout/migration, observability, locale) and surface any gap as an `ASM-N` question.

### Step 4 — Scope Triage, Trade-Off Decisions & Block Confirmation

1. **User-Owned Scope Triage (`## 3. Deferred & Out of Scope`):**
   - Once all features and edge cases are clear, let the user triage excluded items against the `**Goal:**`, keeping **one item per bullet** (never bundle unrelated items on one line):
     - **Deferred:** Reviewed items saved for a later cycle within this feature/module (copied to `docs/modules/<module>/README.md` in Phase 5 Close).
     - **Out of Scope:** Items sitting beyond the stated Goal or owned by a separate module, with a 1-line reason.
2. **Record Trade-Off Decisions Only (`## 4. Key Decisions & Rationale`):**
   - **Only log a `DEC-N` when a real product/behavior alternative was considered and rejected** (e.g. *Pause toggle vs. Permanent delete*, *Unique per business vs. Unique per category*, *Workspace-only vs. Shared marketplace*). Never log Phase 3 schema/package choices (`collection paths`, `intl`, UI library APIs), cite internal reference repos/design systems, or restate an `F-N.x` rule already in `## 2`.
   - Keep every `DEC-N` to a tight 2-line block (`**Choice:**` ≤ 20 words, `**Why:**` ≤ 15 words explicitly naming the rejected alternative or accepted trade-off, zero `;` chaining). `01-discover.md` remains the single home for product and flow decisions (including any uncovered in Phase 2 — Design).
3. **Per-Feature-Block Confirmation:**
   - Present the current `01-discover.md` feature blocks and receive explicit confirmation before requesting final Gate 1 approval.

---

## 4. Exit Gate & Completion Criteria

### Pre-Flight Checklist

Before requesting Phase 1 approval, verify:
- **Goal & Problem Settled:** `**Goal:**` (≤ 30 words, no feature list) and `**The Problem:**` are confirmed in `## 1. At a Glance`.
- **Screen-Anchored Features & Comprehension:** Every `### F-N` title matches all entities inside it; `F-N.x` items follow user-journey order (including workspace entry points) with bold topic anchors, consistent and reachable role tags, inline `e.g.` examples on conditional/format rules, 5–15 words per line (multi-mode views and required/optional fields split cleanly), and all 5 `F-N-E1`–`F-N-E5` edge-case bullets confirmed.
- **Plain Language & Zero Tech/Layout Leaks:** `§§1–5` use 5th-grade English with zero `;` chaining, zero DB paths/field names (`deletedAt`, `updatedAt`), zero package/library/reference-repo/design-system names, and zero Phase 2 layout geometry specs (code and reference pointers sit strictly in `§6`).
- **Broader Picture & Consequences Explored:** Blind spots (Day-2 ops, roles/devices, existing data, active sessions, self-lockout/demotion, auto-defaults/overrides, simpler workflows) and downstream consequences were surfaced and decided.
- **User-Triaged Scope & Trade-Off `DEC-N` Caps:** `## 3` holds one-per-line user-confirmed `Deferred` / `Out of Scope` items; `## 4` logs only real rejected-alternative trade-offs (`Choice` ≤ 20 words, `Why` ≤ 15 words naming the rejected option) with zero feature restatements or contradictions against `## 2`.
- **Glossary, Facts & Questions Current:** `## 5. Glossary (Core Terms)` has plain definitions (≤ 15 words); `## 6. Current System & Verified Facts` has multi-line source-cited verified facts (`Source:` + `Details:` on separate lines); `## 7. Open Questions (ASM-N)` is cleared to `- None.`.

### Requesting User Approval (Phase 0 Protocol)

1. Set Phase 1 to `In Review` in `lifecycle/00-status.md`.
2. Output a concise 1–2 sentence summary linking `[01-discover.md](01-discover.md)` and ask for explicit approval to advance to Phase 2 — Design.
3. Stop calling tools and wait for the user's response (`Approved` → mark `Done` and load `lifecycle-design`; `Changes Requested` → return to `In Progress`; `Blocked` → mark `Blocked`).

---

## 5. Output Template (`lifecycle/01-discover.md`)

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
