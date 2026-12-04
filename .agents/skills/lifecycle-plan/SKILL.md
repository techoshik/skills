---
name: lifecycle-plan
description: Convert approved designs and prototypes into an actionable implementation plan with single-concern feature tasks, verified library seams, task-specific rules, and two-tier verification (Lifecycle: Phase 3 — Plan).
---

# Phase 3 — Lifecycle Plan

## 1. Purpose

Convert approved Designs and Prototypes from Phase 2 into an actionable **Implementation Plan** (`lifecycle/03-plan.md`) with small, single-concern vertical tasks in Create-Before-Read order, verified seams, explicit rule checks, and two-tier verification.

---

## 2. Core Rules

- **Verbatim `F-N` Traceability:** Map every `F-N.x` and `F-N-Ex` from `01-discover.md` to at least one task change (`C1`, `C2`...), copying exact IDs and text into `## Coverage Map (Discover → Plan)` — never renumber, rewrite, or drop items.
- **Small Single-Concern Slices (3–6 Files Target, Max ~8):** Keep each task reviewable in ~5 minutes. Isolate cross-module schema edits, external package updates (`../design_system`), and heavy engines/renderers into dedicated tasks.
- **Prefactoring & Seam Checks Up Front:**
  - _File-Size Limits (900 / 1000 lines):_ Check line counts of modified files; schedule an upfront `Prefactor <Target>` task if any exceeds 900 or will cross 1000 lines.
  - _No Black-Box Libraries:_ Inspect actual source/APIs of non-trivial libraries, design-system widgets/variants, and platform settings (e.g., Web Storage CORS, emulator deps) before locking tasks; record non-obvious constraints in `Seam Note`.
- **Create-Before-Read Vertical Slice Order (Hard Rule):**
  - _Data-Dependency Order:_ Schedule across features as **Rules/Backend → Models/Repo → Create/Authoring (or executable dev/emulator seed) → Browse/List/Search/Filter → Detail/Edit/Toggle/Delete**. Never schedule Read/Filter/Detail `User Verification` before Create/Seed, and never inject `kDebugMode` dummy data into UI widgets.
  - _Reachable Create Entry Point:_ When a Create/Form task precedes the full List/Board task, the Create task (or a prerequisite shell task) MUST wire the route, navigation entry, and a minimal/empty screen with the `+ Add` trigger so live verification works immediately.
  - _Emitter / Consumer Parity:_ Pair every boundary crossing (URL query param, webhook, emitted event, job queue) 1:1.
- **Compile-Clean & Live-Ready:** Every task compiles and passes its checks. Include an emulator target or dev-rules/CORS deploy step before live UI checks when rules/CORS change. Keep `v1` schemas unversioned by default (explicit `v2+` only on breaking changes) with live fallbacks for unmigrated records.
- **Rule Placement & Verbatim Citations:** Match all planned paths, filenames, and widget tiers to `.agents/rules/`. Under **Agent Verification**, write `- Verify <exact condition> (<file> — <Exact Section Heading>)` citing verbatim rule headings.
- **Portable Two-Tier Verification:** Separate **Agent Verification** (rule checks + portable commands, zero `/Users/<name>/...` paths) from **User Verification** (`Setup / Action / Expected`, listing exact files, commands, runtime prereqs, and click steps; use nested sub-bullets when any field has 2+ points).
- **Phase Boundaries & Change-Discovery Gate:** No production code, test execution, or silent scope absorption. On new requirements or scope changes, run Change-Discovery Gate (`lifecycle` §2), sync `01-discover.md` / `02-design.md`, then update tasks. Log friction to `lifecycle/00-refine.md`.

---

## 3. Execution Sequence

### Step 1 — Scope, Prototype Audit & Seam Inspection

1. **Extract Scope & Audit Selected Prototype HTML:** Read `01-discover.md`, `02-design.md`, and the selected prototype HTML files directly. Audit every interactive control and visual micro-element (headers, count badges, status pills, chips, metadata labels) so each is listed in its task's `C1`–`Cn` changes.
2. **Inspect Codebase, Line Counts & Deep-Module Contracts:**
   - Read sibling modules via `index.dart` / `index.ts` only (`deep_modules.md` §1); open internals only for the modified module.
   - Check line counts against 900/1000 lines (schedule `Task 4.0: Prefactor <Target>` if needed) and inspect actual source/APIs of external libraries, design-system widgets, and platform configs (CORS, emulator runtime).
   - **Scale & Read-Cost Bounds:** For unbounded collections (customers, bookings, invoices, logs), default to server-side pagination, indexed search fields, and O(1) point-lookup uniqueness checks; keep typed `Query<T>` internal (never export via `index.*`).
   - Design abstract interfaces (inside owning files, e.g. `<module>_repository.*`) and curated `index.*` exports first; collapse trivial 1-call `use_case`/provider wrappers (`deep_modules.md` §3); prefer boundary tests over brittle internal mocks.

### Step 2 — Sequence Tasks in Create-Before-Read Order

1. **Order Tasks by Data Dependency:**
   - **Prefactoring** _(if near 900/1000 lines)_ → **Shared Schema / External Packages** _(isolated)_ → **Backend + Security Rules (+ Dev Publish Gate)** → **Public `index` Boundary, Models, Mappers & Deep Repository** _(hiding concrete repos, constants, cache mutators; `use_cases/` only for multi-step orchestration)_ → **Pure Engines/Services** _(if complex)_ → **Create / Authoring Slices (with reachable route/nav/`+ Add` shell if List is later)** → **Browse / List / Search / Filter** → **Detail / Update / Toggle / Delete**.
2. **Write Crisp Task Anatomy:**
   - Start `03-plan.md` directly with `### Task 4.1: [Plain-English Goal]` in execution order — no top summary table, and never group under `## F1`, `## F2` if that puts Read before Create.
   - Place task metadata on separate bullet lines right under each heading (above `**Changes:**`) in fixed order:
     - **Blast Radius:** `🟢 Low (<5 words)` / `🔴 High (<5 words)`
     - **Covers:** `` `F1`, `F2` `` _(top-level `F-N` IDs only — never list `F-N.x` or `F-N-Ex` here; those belong exclusively in `## Coverage Map`)_
     - **Depends on:** `` `Task 4.x` `` _(omit if none)_
     - **Rollout Safety:** _(required for every `🔴 High` task — 1 line stating what could break for live users/records if shipped independently and how it stays backward-compatible or fails closed)_
     - **Seam Note:** _(optional — include only for real library, platform, or cross-module contract constraints)_
   - Write **Changes** (`C1`, `C2`...) with short headlines (≤ 12–15 words), crisp sub-bullets (≤ 12 words each, one fact per line, brief `e.g.` examples), and final file lines (`- _File:_ path/to/file (Add|Update|Delete|Refactor|Fix)`).
   - Add **Agent Verification** (verbatim `- Verify` bullets + portable commands) and **User Verification** (`Setup / Action / Expected`).

### Step 3 — Populate Coverage Map & Dashboard

1. **Coverage Map:** Append `## Coverage Map (Discover → Plan)` at the bottom of `03-plan.md` mapping 100% of `F-N.x` and `F-N-Ex` verbatim with zero `⚠️ Missing` rows.
2. **Dashboard (Upon Approval):** Add one `Todo` row per task under Phase 4 in `lifecycle/00-status.md` with matching anchor link `[Task 4.1: <Title>](03-plan.md#task-41-title)`.

---

## 4. Exit Gate

### Pre-Flight Checklist

Before requesting Phase 3 approval, verify:

- **Create-Before-Read & Reachable:** Create/seed precedes Read/Filter; standalone Create wires route + `+ Add`; rules/CORS gated.
- **Small Single-Concern Slices:** Tasks target ~3–6 files; shared schema, external packages, and heavy engines isolated.
- **Seams, Prefactoring & Rollout Safety:** Line limits checked; non-obvious seams noted; every `🔴 High` task has `Rollout Safety`.
- **Deep Modules & Rule Citations:** Public `index.*` designed first; paths/tiers match rules; `- Verify` cites verbatim headings.
- **Portable Two-Tier Verification:** Zero hardcoded user paths; runtime prereqs in `Setup`; `Changes` ≤ 15 words.
- **100% Coverage & Prototype Audit:** Coverage Map has zero `⚠️ Missing` rows; prototype micro-elements listed in `C1`–`Cn`.

### Requesting User Approval (Phase 0 Protocol)

1. Set Phase 3 to `In Review` in `lifecycle/00-status.md`.
2. Output a 1–2 sentence summary linking `[03-plan.md](03-plan.md)` with total task count and `🔴 High` tasks, and ask for explicit approval to advance to Phase 4 — Build.
3. Stop calling tools and wait for explicit approval per Phase 0 Protocol (on `Approved`, mark Phase 3 `Done`, populate Phase 4 rows in `00-status.md`, and load `lifecycle-build`).

---

## 5. Templates

### `lifecycle/03-plan.md`

```markdown
# Plan: [Requirement / Feature Name]

### Task 4.1: Auth & Schema Foundation

- **Blast Radius:** 🔴 High (shared database schema & models)
- **Covers:** `F1`, `F2`
- **Rollout Safety:** _(Required for `🔴 High`)_ Existing `User` records default `sessionCount` to `0` and `activeDeviceIds` to `[]`; migration rolls back cleanly.
- **Seam Note:** _(Optional — include only for complex libraries or cross-module contracts)_ Document verified API/focus/layout constraint here.

**Changes:**

- **C1:** Create `users` table with unique lowercase `email` index
  - _File:_ `src/migrations/001_auth_tables.sql` (Add)
- **C2:** Add session fields to `User` model
  - `sessionCount` defaults to `0`; `activeDeviceIds` defaults to `[]`
  - Enforce max 5 concurrent devices
  - _File:_ `src/models/user.ts` (Update)
  - _File:_ `src/models/user.test.ts` (Update)

**Agent Verification:**

- Verify migration is idempotent and rollback drops added tables cleanly (`.agents/rules/database_migrations.md` — Idempotent Migrations)
- Verify token expiry and session bounds fail closed on invalid input (`.agents/rules/security_invariants.md` — Token Validation)
- Run project linter/typecheck -> 0 errors.
- Run `npm run migrate:up && npm run migrate:down` -> migrations apply and roll back cleanly.

> **User Verification**
>
> - **Setup:** _(Use nested sub-bullets whenever Setup, Action, or Expected has 2+ points; keep 1-point items inline)_
>   - Open `src/migrations/001_auth_tables.sql` and `src/models/user.ts` (or run `git diff src/migrations/001_auth_tables.sql src/models/user.ts`).
>   - Confirm local test database is running.
> - **Action:**
>   - Confirm `sessionCount` and `activeDeviceIds` default safely for existing records.
>   - Confirm the unique `email` index is lowercase.
> - **Expected:** Schema and model defaults match approved requirements with zero breaking changes for live data.

---

### Task 4.2: Create Item Flow

- **Blast Radius:** 🟢 Low (new feature create flow)
- **Covers:** `F2`
- **Depends on:** `Task 4.1`

### Task 4.3: Item List & Filter View

- **Blast Radius:** 🟢 Low (feature list and filters)
- **Covers:** `F1`
- **Depends on:** `Task 4.2`

---

## Coverage Map (Discover → Plan)

| ID        | Verbatim Item from `01-discover.md` | Planned In      |
| :-------- | :---------------------------------- | :-------------- |
| **F1.1**  | [Exact summary of `F1.1`]           | Task 4.x (`C1`) |
| **F1-E1** | [Exact summary of `F1-E1`]          | Task 4.x (`C2`) |
```
