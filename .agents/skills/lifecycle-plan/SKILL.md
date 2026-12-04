---
name: lifecycle-plan
description: Convert approved designs and prototypes into an actionable implementation plan with single-concern feature tasks, verified library seams, task-specific rules, and two-tier verification (Lifecycle: Phase 3 — Plan).
---

# Phase 3 — Lifecycle Plan

## 1. Purpose

> **Core Mental Model:** Map every `F-N` feature to small, single-concern vertical tasks in verifiable order. Verify complex library seams before locking changes. Assign rules where the code changes, verify automated checks first, and give the user crisp verification steps.

Convert approved Designs and Prototypes from Phase 2 into a clean, actionable **Implementation Plan** (`lifecycle/03-plan.md`).

---

## 2. Core Rules

- **Verbatim `F-N` Traceability (`Discover → Plan`):** Every `F-N.x` item and `F-N-Ex` edge case in `lifecycle/01-discover.md` must map to at least one task change (`C1`, `C2`...), copying exact IDs and meanings verbatim into `## Coverage Map (Discover → Plan)` at the bottom of `03-plan.md` — never renumber, rewrite, or silently drop items.
- **Small, Single-Concern Vertical Slices (3–6 Files Target):** Keep every task reviewable in ~5 minutes (**3–6 files**, max ~8) and scoped to one concern. Isolate cross-module schema edits (e.g. shared `Business` fields), external package updates (`../design_system`), and heavy computation/rendering/export engines into their own tasks rather than bundling them with new module files or full UI screens.
- **Prefactoring & Complete Seam Checks Up Front:**
  - *File-Size Thresholds (900 / 1000 lines):* Check line counts of every existing file being modified; if it exceeds 900 lines or will cross 1000 lines, schedule an upfront `Prefactor <Target>` task first.
  - *No Black-Box Libraries or Platform Surprises:* Before locking tasks, inspect the actual API/source of every non-trivial library, design-system widget/variant (e.g. side-panel dialogs, error button colors, dropdowns), and platform requirement (e.g. Web Storage CORS, emulator runtime deps) used by the prototypes. Record non-obvious constraints in `**Seam Note:**` (never waste it on routine build commands).
- **Create-Before-Read Vertical Slice Order (Hard Rule):** Never order tasks linearly by `F1 → F2 → F3` screen headings when `F1` is a Read/List/Detail screen and `F2`/`F3` author the records. Schedule across features in strict data-dependency order: **Rules/Backend → Models/Repo → Create/Authoring (or executable dev/emulator seed) → Browse/List/Search/Filter → Detail/Edit/Toggle/Delete**. Never schedule a Browse, Filter, or Detail `User Verification` task before Create/Seed exists — and never inject temporary `kDebugMode` dummy data into UI widgets to work around missing Create tasks. Every boundary crossing (URL query param, webhook, emitted event, job queue) must also pair its emitter and consumer 1:1.
- **Compile-Clean Slices & Live Dev Readiness:** Every task must compile and pass its own checks. When rules or CORS change before live UI `User Verification`, include an explicit emulator target or dev-rules/CORS deploy step so manual testing is never blocked on stale dev rules. Schema changes across deployed layers must keep `v1` unversioned by default, introduce explicit `v2+` versioning only on breaking changes, and include live data fallbacks for unmigrated records.
- **Rule-File Placement & Verbatim Citations:** Verify every planned directory, filename, and widget tier matches `.agents/rules/` (e.g. `core/adapters/` not `core/platform/`, `<module>_repository.dart`, Tier 1 same-file private widgets by default unless a Tier 2 `widgets/` split is justified by size). Under **Agent Verification**, write concrete `- Verify <exact condition> (<file> — <Exact Section Heading>)` bullets citing verbatim rule section titles — never merge or invent section names.
- **Two-Tier Portable Verification (Zero Hunting in Setup):** Separate **Agent Verification** (explicit rule checks + portable linter/test commands, never hardcoded `/Users/<name>/...` personal paths) from **User Verification** (`Setup / Action / Expected`). `Setup` must list exact files, exact portable commands, required runtime/emulator prereqs (e.g. JDK version, CORS), and click-by-click app steps. Whenever `Setup`, `Action`, or `Expected` has more than one point, list each point as a nested sub-bullet (`>   - ...`) instead of combining them on a single line.
- **Strict Phase Boundaries & Change-Discovery Gate:** No production code, no test execution, and no silent scope absorption. If a new requirement or behavioral/scope change surfaces during Plan, pause and run the Change-Discovery Gate (check gaps and consequences and finalize with the user first), update `01-discover.md` (and `02-design.md` if flows change), and only then update tasks. Append planning friction to `lifecycle/refine.md`.

---

## 3. Execution Sequence

### Step 1 — Input Review, Seam Inspection & Prefactoring Check

1. **Extract Confirmed Scope:** Read `lifecycle/01-discover.md` (`F-N` headings, `F-N.x` items, `F-N-Ex` edge cases) and `lifecycle/02-design.md` (flows and selected prototype options). Every interactive element in the approved prototype must trace to an `F-N.x` item.
2. **Inspect Codebase, Line Counts & Deep-Module Contracts:**
   - Read sibling/dependency modules via `index.dart` / `index.ts` only (`deep_modules.md` §1); open internal files only for the module being modified.
   - Check line counts of every existing file to be modified against the 900/1000-line threshold (schedule `Task 4.0: Prefactor <Target>` if needed).
   - Inspect actual source/APIs of every third-party library, external design-system widget/variant (dialogs, button color roles, dropdowns), custom embed, or platform config (e.g. Web Storage CORS, emulator runtime deps) used by the approved prototypes.
   - **Scale & Read-Cost Bounds:** For high-volume or unbounded collections (e.g., customers, bookings, invoices, logs), default to server-side pagination, indexed search fields, and O(1) point-lookup uniqueness checks instead of loading full collections into memory; keep any typed pagination `Query<T>` internal to the module (never export it via `index.*`).
   - Design the module's **abstract interfaces (inside their owning files, e.g. `<module>_repository.*`) and curated `index.dart` / `index.ts` public exports first** before planning internal folders, collapse trivial 1-call `use_case` / provider wrappers into the deep repository/module (`deep_modules.md` §3), plan **boundary tests** over brittle internal mocks, and verify paths/widget tiers against `.agents/rules/`.

### Step 2 — Sequence Across Features in Create-Before-Read Order

1. **Order Tasks by Data Dependency Across Features (`F-N`):**
   - **Prefactoring (if needed):** Split files near 900/1000 lines first.
   - **Shared Schema / External Package Seams (isolated):** Separate cross-module model changes or external package updates from net-new module slices.
   - **Backend + Security Rules (+ Dev Publish Gate):** Server functions/APIs + DB/storage rules + Web CORS + emulator tests (plus explicit dev deploy note or emulator target before live UI verification).
   - **Public `index` Boundary, Models, Mappers & Deep Repository:** Define abstract repository interfaces inside `<module>_repository.*`, models, `<module>_mappers.*`, deep repository, validators, and curated `index.dart` / `index.ts` selective exports (hiding concrete repositories, raw constants, and cache mutators; `use_cases/` only for complex multi-step orchestration).
   - **Pure Engines / Services (when complex):** Dedicated task for parsers, compilers, resolvers, or export/PDF renderers.
   - **Create / Authoring Slices FIRST (or Executable Seed):** Implement Create/Add UI (or an executable dev/emulator seed step) **before** any List, Search, Filter, Card Grid, or Detail `User Verification` task so real records exist immediately without temporary `kDebugMode` dummy data.
   - **Browse / List / Search / Filter Slices:** Implement catalog/list/filter views once Create or Seed can populate real records.
   - **Detail, Update, Toggle & Delete Slices:** Secondary modifiers, status toggles, soft/hard delete, and cross-module entry buttons.
2. **Write Crisp Task Anatomy (Execution-Order Structure):**
   - Start `lifecycle/03-plan.md` directly with `### Task 4.1: [Plain-English Goal]` in true Create-Before-Read execution order — never add a top summary table (which tempts agents to skim instead of reading full task specs), and never group under `## F1`, `## F2`, `## F3` headers if that would put Browse ahead of Create.
   - Tag each task header inline: `**Covers:** F1, F2 | **Depends on:** Task 4.x *(if non-obvious)* | **Blast Radius:** 🟢 Low (<5 words) / 🔴 High (<5 words)`.
   - Write **Changes** (`C1`, `C2`...) as a short headline (**≤ 12–15 words**) with crisp sub-bullets (**≤ 12 words each**, one fact per line, zero 20+ word parenthetical chains, plus brief `e.g.` examples for conditional rules). List each target file with its action verb (`Add`, `Update`, `Delete`, `Refactor`, `Fix`) as its own final sub-bullet (`- _File:_ path/to/file (Add)`). Add a 1-line `**Seam Note:**` only for real library, platform, or cross-module contract constraints.
   - Specify **Agent Verification** (`- Verify <exact condition> (<file> — <Exact Section Heading>)` + portable linter/test commands) and **User Verification** (`Setup / Action / Expected`, including runtime prereqs).

### Step 3 — Populate Coverage Map & Dashboard Upon Approval

1. **Append `## Coverage Map (Discover → Plan)` at the Bottom of `03-plan.md`:**
   - Map every `F-N.x` item and `F-N-Ex` edge case verbatim from `01-discover.md` to its owning `Task 4.x (CN)` with zero `⚠️ Missing` rows.
2. **Populate `lifecycle/00-status.md` Upon User Approval:**
   - Add one row per planned task under Phase 4 Build with status `Todo` and matching markdown anchor link `[Task 4.1: <Title>](03-plan.md#task-41-title)`.

---

## 4. Exit Gate & Completion Criteria

### Pre-Flight Checklist

Before requesting Phase 3 approval, verify:
- **Create-Before-Read Execution Order:** Every Create/Authoring (or executable seed) slice precedes its dependent Browse, Filter, Search, or Detail `User Verification` task (zero temporary `kDebugMode` dummy-data workarounds), and rule/CORS changes have an emulator target or dev deploy gate before live UI checks.
- **Small Single-Concern Tasks:** Every task targets ~3–6 files and isolates cross-module schema edits, external package changes, and heavy engines from new module slices and full UI screens.
- **Seams, Prefactoring & Compatibility Verified:** Modified file line counts, external widget/variant parity, and platform settings (e.g. CORS, emulator runtime deps) are verified and captured in `**Seam Note:**` where non-obvious, with live fallbacks for schema changes.
- **Deep Modules, Rule-File Placement & Verbatim Citations:** New/modified modules design abstract interfaces in their owning files with selective `index.dart` / `index.ts` boundaries first (zero shallow pass-through `use_case` wrappers per `deep_modules.md` §§1, 3) and boundary-focused tests; planned paths and widget tiers strictly match `.agents/rules/` (`core/adapters/`, `core/mappers/`, `<module>_mappers.*`, Tier 1 vs. Tier 2 `widgets/`); every `- Verify ...` check cites a verbatim rule section heading; every emitter/consumer boundary pairs 1:1.
- **Two-Tier Portable Verification:** Every task uses portable commands (no hardcoded `/Users/<name>/...` paths), lists runtime prereqs in `Setup`, and has `Changes` bullets ≤ 15 words.
- **Coverage Map Complete & Verbatim:** `## Coverage Map (Discover → Plan)` at the bottom accounts for 100% of `F-N.x` and `F-N-Ex` items verbatim (covering every `F-N` from `01-discover.md`) with zero `⚠️ Missing` rows.

### Requesting User Approval (Phase 0 Protocol)

1. Set Phase 3 to `In Review` in `lifecycle/00-status.md`.
2. Output a concise 1–2 sentence summary linking `[03-plan.md](03-plan.md)` with total task count and high blast-radius tasks, and ask for explicit approval to advance to Phase 4 — Build.
3. Stop calling tools and wait for the user's response (`Approved` → mark Phase 3 `Done`, populate Phase 4 task rows in `00-status.md`, load `lifecycle-build`; `Changes Requested` → return to `In Progress`; `Blocked` → mark `Blocked`).

---

## 5. Output Template (`lifecycle/03-plan.md`)

```markdown
# Plan: [Requirement / Feature Name]

### Task 4.1: Auth & Schema Foundation

**Covers:** `F1`, `F2` | **Blast Radius:** 🔴 High (shared database schema & models)

**Changes:**
- **C1:** Create `users` table with unique lowercase `email` index
  - _File:_ `src/migrations/001_auth_tables.sql` (Add)
- **C2:** Add session fields to `User` model
  - `sessionCount` defaults to `0`; `activeDeviceIds` defaults to `[]`
  - Enforce max 5 concurrent devices
  - _File:_ `src/models/user.ts` (Update)
  - _File:_ `src/models/user.test.ts` (Update)
- **Seam Note:** *(Optional — include only for complex libraries or cross-module contracts)* Document verified API/focus/layout constraint here.

**Agent Verification:**
- Verify migration is idempotent and rollback drops added tables cleanly (`.agents/rules/database_migrations.md` — Idempotent Migrations)
- Verify token expiry and session bounds fail closed on invalid input (`.agents/rules/security_invariants.md` — Token Validation)
- Run project linter/typecheck -> 0 errors.
- Run `npm run migrate:up && npm run migrate:down` -> migrations apply and roll back cleanly.

> **User Verification**
> - **Setup:** *(Use nested sub-bullets whenever Setup, Action, or Expected has 2+ points; keep 1-point items inline)*
>   - Open `src/migrations/001_auth_tables.sql` and `src/models/user.ts` (or run `git diff src/migrations/001_auth_tables.sql src/models/user.ts`).
>   - Confirm local test database is running.
> - **Action:**
>   - Confirm `sessionCount` and `activeDeviceIds` default safely for existing records.
>   - Confirm the unique `email` index is lowercase.
> - **Expected:** Schema and model defaults match approved requirements with zero breaking changes for live data.

---

### Task 4.2: Create Item Flow

**Covers:** `F2` | **Depends on:** `Task 4.1` | **Blast Radius:** 🟢 Low (new feature create flow)

### Task 4.3: Item List & Filter View

**Covers:** `F1` | **Depends on:** `Task 4.2` | **Blast Radius:** 🟢 Low (feature list and filters)

---

## Coverage Map (Discover → Plan)

| ID | Verbatim Item from `01-discover.md` | Planned In |
| :--- | :--- | :--- |
| **F1.1** | [Exact summary of `F1.1`] | Task 4.x (`C1`) |
| **F1-E1** | [Exact summary of `F1-E1`] | Task 4.x (`C2`) |
```
