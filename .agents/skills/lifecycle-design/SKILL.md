---
name: lifecycle-design
description: Transform confirmed requirements into validated 1:1 visual flows and modular interactive HTML prototypes (Lifecycle: Phase 2 — Design).
---

# Phase 2 — Lifecycle Design

## 1. Purpose

Visualize every `F-N` screen and flow, catch dead-ends early, and validate UX with lightweight interactive prototypes before writing production code. Runs in two sequential stages with explicit human gates:

- **Stage 2.1 — Flow Design:** Model user journeys, decision branches, and recovery loops in `lifecycle/02-design.md` (mandatory for all tasks).
- **Stage 2.2 — Modular Prototyping:** Build zero-build interactive HTML prototypes in `lifecycle/prototype/` linked from `lifecycle/02-prototype.html` (**UI tasks only** — mark `Skipped (N/A)` in `00-status.md` for pure backend tasks and advance to Phase 3).

---

## 2. Core Rules

- **1:1 `F-N` Correlation:** Every `### F-N` in `01-discover.md` maps 1:1 to an entry in `## 1. UI Prototypes` and a workflow in `## 2. Workflows` using the exact same `F-N` heading.
- **Change-Discovery Gate:** Never treat exploratory questions or new behavioral/scope changes as implicit approval. Pause, check gaps and consequences, finalize with the user, and sync `01-discover.md` first _(trivial copy/visual polish applies directly)_.
- **Zero Dead-Ends & Focused Diagrams:** Every error, validation, timeout, empty, and role-gated branch must route to a clear recovery or explicit read-only end. Keep each Mermaid diagram to one journey (~12–18 nodes max; split multi-journey `F-N` flows cleanly) using exact UI labels from `01-discover.md`.
- **3 Structurally Distinct Variants Per UI `F-N`:** Every UI `F-N` gets its own `lifecycle/prototype/<f-n-slug>/` folder with `option-a.html`, `option-b.html`, and `option-c.html` (cosmetic/color tweaks don't count). Include an entity switcher for multi-entity `F-N` flows. Never skip a UI `F-N` or combine multiple `F-N` features into one file.
- **Zero-Build & Design-System Parity:** Read `.agents/rules/design_system.md` before writing HTML (neutral light fallback if absent). Build zero-build prototypes with sticky Hub/Option/State navigation and real HTML modals (never `window.alert`/`confirm`/`prompt`); flag missing widgets/variants to `lifecycle/00-refine.md` at Gate 2.2.
- **Canonical Annotations & Clean Copy:** Annotate major regions with canonical widget comments, use plain 5th-grade English (zero dev hints), and render required `Empty`-state CTAs.
- **Discover Owns Decisions (`01-discover.md`):** Never record new requirements or decisions only in `02-design.md`. Push every discovered gap upstream immediately (`F-N.x`, `DEC-N`, or `ASM-N`) and keep `02-design.md` and `02-prototype.html` synced. If Plan was already approved, follow Mid-Flight Scope Realignment (`lifecycle` §3.4).
- **Phase Boundaries & Friction Logging:** No production code, DB schemas/API specs, or task breakdowns. Log Mermaid/prototyping/skill friction to `lifecycle/00-refine.md`.

---

## 3. Execution Sequence

### 3.1 Stage 2.1 — Flow Design

1. **Read Discover & Trace Seams:** Read `lifecycle/01-discover.md` (`F-N`, `F-N.x`, `F-N-E1..E5`) and inspect sibling module boundaries via `index.dart` / `index.ts` first (open internals only for modified modules).
2. **Model One Focused Mermaid Diagram Per `F-N` (`## 2. Workflows`):**
   - Cover happy path, decision branches, and error recovery loops (Zero Dead-Ends); include a concise before/after diff for modified flows.
   - **Mermaid Syntax Safety:**
     - Use only `flowchart TD`, `flowchart LR`, `sequenceDiagram` (with `autonumber`), or `stateDiagram-v2`.
     - Quote node labels with special chars, brackets, or parentheses (`id["Action (Details)"]`).
     - No parentheses in edge labels (`|No - Retry|`, not `|No (Retry)|`).
     - Never nest `alt` blocks in sequence diagrams (use sequential `opt` blocks).
     - Place fenced Mermaid blocks flush at column 0 under `### F-N` headings (never inside bullets).
3. **Two-Way Reconciliation Audit (Flow ↔ Discover):**
   - _In Flow, Not in Discover_ → ask user: **A — Add to Discover (`F-N.x`)**, **B — Remove from Flow**, or **C — Defer**.
   - _In Discover, Missing from Flow_ → ask user: **A — Add to Flow**, **B — Move to Deferred**, or **C — Remove as Out of Scope**.
   - Resolve all mismatches before Gate 2.1.
4. **Gate 2.1 Approval:** Set `Stage 2.1 — Flow Design` to `In Review` in `00-status.md`, link `[02-design.md](02-design.md)` in chat (1–2 sentences), and stop for explicit approval. On `Approved`, mark Stage 2.1 `Done` and advance to Stage 2.2 (or mark Stage 2.2 `Skipped (N/A)` for non-UI tasks and advance to Phase 3).

### 3.2 Stage 2.2 — Modular Prototyping & Upstream Sync _(UI Only)_

1. **Directory Structure (One Folder With 3 Variants Per UI `F-N`):**
   ```text
   lifecycle/
   ├── 02-design.md
   ├── 02-prototype.html           # Hub: every UI F-N with trade-offs & launch links
   └── prototype/
       ├── <f1-slug>/              # option-a.html, option-b.html, option-c.html
       └── <f2-slug>/              # option-a.html, option-b.html, option-c.html
   ```
2. **Build Self-Contained Prototype Files:**
   - **Read `.agents/rules/design_system.md` first** to match colors, spacing, radii, icons, and canonical widgets; log any missing widget/variant in `lifecycle/00-refine.md` immediately.
   - Use inline `<style>` and vanilla JS (Tailwind CDN optional; zero build steps).
   - Include a sticky top bar: `← Hub`, active-highlighted **`Option A | Option B | Option C`** switchers, state switchers (`Default`, `Empty`, `Loading`, `Error`, `Edge / Roles`), and real HTML modals/toasts.
   - Cover all entities in multi-entity `F-N` flows, render required `Empty`-state CTAs (`F-N-E1`), and add a collapsible payload drawer for async flows (OTPs, emails).
   - **Messy-Data & Role Stress Test:** Include at least one very long name/title, one item with all optional fields empty, and one high-density/large-value case; ensure `Edge / Roles` actually hides restricted controls/fields for non-admin roles so wrapping and toolbar spacing are verified before Build.
   - Annotate major regions with canonical widget comments (`<!-- App Bar -->`, `<!-- ThanksPillSelector -->`, `<!-- DropdownMenu -->`, `<!-- Side Panel -->`, `<!-- Modal Dialog -->`) and use plain 5th-grade copy (zero dev hints).
3. **Assemble Prototype Hub (`lifecycle/02-prototype.html`):**
   - List every `F-N` screen with links to its 3 variants and a brief **"Needs Decision"** trade-off note (noting parts can be mixed and merged).
4. **Two-Way Reconciliation Audit (Prototype ↔ Discover):**
   - Verify every control, input, state, and visual micro-element (headers, count badges, status pills, chips, secondary metadata) maps to an `F-N.x` item in `01-discover.md` (or is noted in `02-design.md`) and vice versa. Push confirmed additions upstream before exit approval.
5. **Record Selection & Sync Mix-and-Match Tweaks:**
   - At Gate 2.2 (`In Review`), mark each `F-N` under `## 1. UI Prototypes` as `Pending Selection`.
   - After selection, record **Selected** (option + mix-and-merge tweaks) and **Why Rejected** (≤ 20 words), then sync any changes into `## 2. Workflows`, `02-prototype.html`, and `01-discover.md`.

---

## 4. Exit Gate

### Pre-Flight Checklist

Before requesting Phase 2 exit approval, verify:

- **1:1 `F-N` Traceability:** Every `F-N` maps to a workflow in `02-design.md` and prototype link in `02-prototype.html`.
- **Zero Dead-Ends & Valid Mermaid:** All branches recover cleanly; diagrams stay focused (~12–18 nodes) and synced.
- **Prototypes Complete & Stress-Tested:** 3 variants per UI `F-N`, design-system aligned, messy-data/role-tested, missing widgets logged.
- **Two-Way Reconciliation Clean:** Zero unresolved mismatches across Discover, Design, and Prototypes (including visual micro-elements).

### Requesting User Approval (Phase 0 Protocol)

1. Set `Stage 2.2 — Interactive Prototype` to `In Review` in `lifecycle/00-status.md`.
2. Output a 1–2 sentence summary linking `[02-design.md](02-design.md)` (and `[02-prototype.html](02-prototype.html)` if UI) and ask for explicit approval to advance to Phase 3 — Plan.
3. Stop calling tools and wait for explicit approval per Phase 0 Protocol (on `Approved`, mark Phase 2 `Done` and load `lifecycle-plan`).

---

## 5. Templates

### `lifecycle/02-design.md`

````markdown
# Design: [Requirement / Feature Name]

## 1. UI Prototypes

- **Prototype Hub:** [02-prototype.html](02-prototype.html) _(or `Skipped — N/A for Non-UI`)_
- **F1 — [Screen 1 Name]:** `Pending Selection` _(after Gate 2.2, replace with compact bullets below)_
  - **Selected:** [Option B](prototype/<slug>/option-b.html) _(plus any mix-and-merge tweaks)_
  - **Why Rejected Others:** [≤ 20 words on why Option A/C were rejected]
- **F2 — [Screen 2 Name]:** `Pending Selection`

## 2. Workflows

### F1 — [Screen or Flow Name]

```mermaid
flowchart TD
  Start["Open Screen"] --> Validate{"Input Valid?"}
  Validate -- "No - Show Error" --> Recover["Highlight Field & Keep Input"]
  Recover --> Start
  Validate -- "Yes" --> Save["Save Record"]
  Save --> Done["Show Success Toast"]
```

### F2 — [Screen or Flow Name]

```mermaid
sequenceDiagram
  autonumber
  actor User
  participant App as Client UI
  participant DB as Database
  User->>App: Trigger Action
  App->>DB: Request
  DB-->>App: Response
  App-->>User: Visual Feedback
```

### Shared — Error Recovery

```mermaid
flowchart TD
  Err["Network Drop / Failure"] --> Banner["Show Retry Toast with Cached Input"]
  Banner --> Choice{"User Action"}
  Choice -- "Retry" --> Run["Re-run Operation"]
  Choice -- "Cancel" --> Safe["Return to Previous Safe State"]
```
````
