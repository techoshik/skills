---
name: lifecycle-close
description: Verify complete outcomes, audit code quality, assess improvement opportunities, synchronize permanent docs, synthesize friction logs, and complete handover (Lifecycle: Phase 5 — Close).
---

# Phase 5 — Lifecycle Close

## 1. Purpose

Independently verify the complete integrated implementation against `lifecycle/01-discover.md`, audit seams and hygiene, sync permanent docs and `lifecycle/00-refine.md`, and hand over a ready-to-paste PR summary in `lifecycle/05-close.md`.

---

## 2. Core Rules

- **Real Evidence Over Checklists:** Verify the whole system against the Goal and exact `F-N` features in `01-discover.md` using actual code, analyzer, and test runs. Report every check honestly as `Passed`, `Failed`, or `Not Run` (separating pre-existing failures from regressions).
- **Orphan, Anchor & Upstream Sync Audit:** Grep for orphaned exports, dead routes, dangling imports, stale test mocks, temporary seeders, and debug logs. Confirm `00-status.md` task titles/anchors match `03-plan.md` and mid-build UX tweaks are synced to `01-discover.md` / `02-design.md`.
- **Recommend Proactively, Never Edit Unapproved:** Present deduplication or quality improvements on touched files in chat with trade-offs, but never implement any extra change without explicit approval. Never touch shared cross-module files without permission.
- **Mechanical Fixes vs. Returning to Build:** Fix trivial typos or unused imports on touched files in-place and re-verify; route any behavioral, architectural, data-integrity, or security defect back to Phase 4 — Build.
- **Verified Truth Only in Permanent Docs:** Update `docs/modules/` and root `GLOSSARY.md` strictly with verified final behavior. Copy `**Deferred:**` items from `01-discover.md` and user-deferred Step 2 improvements into the module's permanent backlog doc.
- **Friction Log Status Sync (`lifecycle/00-refine.md`):** Review 100% of entries, update resolved statuses (`Applied` / `Verified`), and classify managed `.agents/rules/*.md` gaps strictly as `Framework-wide` (never `Project-local`). Never duplicate `00-refine.md` entries into `05-close.md`.
- **Preserve `lifecycle/` Until Authorized:** Never delete or move `lifecycle/` without explicit user choice (`Delete`, `Archive`, or `Keep`). No ad-hoc scope expansion in Close — run Change-Discovery Gate (`lifecycle` §2) and route back to Build/Discover or permanent backlog.

---

## 3. Execution Sequence

### 3.1 Step 1 — Integrated Verification & Technical Audit

1. **Verify Goal & Exact `F-N` Traceability:** Trace every `F-N` feature from `01-discover.md` into code and tests using exact `F-N` IDs; verify end-to-end journeys (empty, validation, permissions, concurrency, failure paths).
2. **Audit Seams, Security, Boundaries & Orphans:**
   - Verify authorization at enforcement boundaries (not merely hidden UI).
   - **Deep Module & Index Boundary Audit:** Confirm `index.dart` / `index.ts` uses selective named exports with docstrings exposing only public contracts (hiding concrete repos, raw constants, cache mutators), zero shallow pass-through `use_case` wrappers (`deep_modules.md` §§1, 3), and boundary-focused tests.
   - `grep` for orphaned exports, dead routes, dangling imports, stale mocks, and debug logs (`console.log`, `print`, `debugger`).
   - Confirm `00-status.md` titles/anchors match `03-plan.md` and mid-build UX tweaks are synced to `01-discover.md` / `02-design.md`.
3. **Run Global Verification Suite:** Execute the project linter/analyzer and relevant test suites; record exact commands and honest results (`Passed` / `Failed` / `Not Run`) under `### Verification` in `05-close.md`. Fix trivial typos/unused imports in-place; halt and return to Phase 4 for any behavioral or security defect.

### 3.2 Step 2 — Improvement Assessment

1. **Scan Touched Files:** Identify intra-module duplication or modernization opportunities (never touch shared cross-module files without permission).
2. **Recommend in Chat Only:** Present worthwhile items with **Location**, **Proposed Change**, and **Recommendation** (implement via Phase 4, plan follow-up, or defer). Wait for explicit approval before implementing; copy user-deferred items into the module's permanent backlog doc.

### 3.3 Step 3 — Permanent Docs, Friction Sync & PR Handover

1. **Sync Permanent Docs (`docs/` & `GLOSSARY.md`):**
   - **Module Doc (`docs/modules/<module>/README.md` or `<module>.md`):** Purpose, models, schemas, feature index, boundaries, and all `Deferred` items from `01-discover.md` + Step 2 under `Deferred (Future Backlog)`.
   - **Feature Doc (`docs/modules/<module>/feature_<name>.md`, if split):** Verified workflows, alternate/failure paths, Business Rules (`BR-X`), file touchpoints, security constraints, and Decisions (`DEC-X`).
   - **Root Updates:** Update `README.md` if setup/commands changed; promote terms from `01-discover.md` `## 5` into root `GLOSSARY.md` (create if missing).
2. **Write Lean PR Summary (`lifecycle/05-close.md`):** Keep `05-close.md` strictly as a ready-to-paste PR Summary: **Pull Request Title** (`feat(<module>): ...` on the next line) and **Pull Request Description** (`Summary`, crisp `Key Changes & Touchpoints` ≤ 20 words/line, `Verification`, and optional `Known Limitations`). No redundant audit logs, friction copies, or cleanup boilerplate.
3. **Sync `lifecycle/00-refine.md`:** Review every entry, update stale `Status` fields (`Applied` / `Verified`), and confirm managed rule/skill entries are `Framework-wide`.
4. **Prepare Artifact Cleanup:** Run read-only `git status` before asking the cleanup choice at Gate 5 (`Delete`, `Archive` to `docs/archive/<feature-name>/`, or `Keep` *(Default)*); execute only the authorized choice.

---

## 4. Exit Gate

### Pre-Flight Checklist

Before requesting final approval, verify:
- **Outcomes & Boundaries Verified:** Goal, `F-N` features, orphans, `00-status.md` anchors, and `index.*` boundaries clean.
- **Global Checks Recorded:** Linter/analyzer and test suites run and recorded honestly in `05-close.md`.
- **Improvements Decided:** Worthwhile opportunities presented in chat; deferred items added to module backlog docs.
- **Permanent Docs & Glossary Synced:** `docs/modules/` and root `GLOSSARY.md` reflect verified truth.
- **Friction & Cleanup Ready:** `lifecycle/00-refine.md` statuses synced; lean PR summary in `05-close.md`; cleanup asked in chat.

### Requesting User Approval (Phase 0 Protocol)

1. Set Phase 5 to `In Review` in `lifecycle/00-status.md`.
2. Output a 1–2 sentence summary linking `[05-close.md](05-close.md)` and ask the user to choose **Delete**, **Archive**, or **Keep** for `lifecycle/`.
3. Stop calling tools and wait for explicit approval per Phase 0 Protocol (on `Approved`, mark Phase 5 `Done`; working tree ready for manual Git commit).

---

## 5. Templates

### `lifecycle/05-close.md`

```markdown
# Close: [Requirement / Feature Name]

## Pull Request Title

`feat(<module>): <concise summary of delivered change>`

## Pull Request Description

````markdown
### Summary
[1–2 concise paragraphs describing the delivered capability]

### Key Changes & Touchpoints
- `path/to/file1.ext`: [1 short bullet per layer/concern, ≤ 20 words — avoid packing 10+ files into one line]
- `path/to/file2.ext`: [1-line change description]

### Verification
- `<linter/analyzer command>`: Passed ([notes])
- `<test command>`: Passed ([X/X tests])
- User verification confirmed

### Known Limitations *(Optional — omit if none)*
- [Brief 1-line limitation or follow-up note]
````
```

### `docs/modules/<module>/README.md`

```markdown
# Module: <Module Name>

## 1. At a Glance
- **Purpose:** <1-line summary of what business area this module owns>
- **Owns:** <Core responsibilities or data models>
- **Does not own:** <Important ownership boundary or delegated responsibilities>

## 2. Shared Concepts & Data Models
- **`<Core Model / Entity>`:** `<path/to/model.ext>` — <1-line purpose in this module>

## 3. Data & Storage Schemas
- **`<collection_or_table>`** (`key: <auto-id / userId>`): <1-line purpose, key fields, and consistency rules>

## 4. Feature Directory Index
- **[`feature_<name_1>.md`](feature_<name_1>.md):** <1-line capability summary>

## 5. Scope Boundaries & Cross-Module Dependencies
- **Consumes:** `<Module / Service>`: <Data or event read/consumed>
- **Exposes:** `<Service / Stream / Event>`: <Public API contract exposed to callers>
- **Delegated ownership:** `<Capability>`: <Which module owns this responsibility instead>
- **Deferred (Future Backlog):** `<Deferred Idea>`: <1-line summary and why deferred>
```

### `docs/modules/<module>/feature_<name>.md`

```markdown
# Feature: <Feature Name>

## At a Glance
- **Problem:** <1-line user or operational pain this feature addresses>
- **Capability:** <1-line summary of what this feature enables>
- **Entry point:** `<Route /items, button on FeatureCard, or background push event>`

## 1. Primary Workflow
1. <User action or trigger event>
2. <Validation, state transition, or controller/repository dispatch>
3. <Observable UI or persistence result>

## 2. Important Alternate & Failure Paths
- **Empty / first use:** <Behavior when 0 records exist or unconfigured>
- **Validation / error / offline:** <Failure behavior and recovery>
- **Permissions / tenancy:** <Allowed vs. denied behavior>
- **Concurrency / retry:** <Debounce, lock, idempotency, or stale-state guard>
- **Data lifecycle / side effects:** <Linked records, audit trail, migration, or cleanup>

## 3. Business Rules & Module Invariants
- **BR-1 (`<Rule Name>`):** <1-line state, calculation, or validation law>
- **BR-2 (`<Rule Name>`):** <1-line permission, lifecycle, or consistency law>

## 4. Architecture & File Touchpoints
- **Controllers & State:** `<path/to/file>` — <1-line responsibility>
- **Views & UI Components:** `<path/to/file>` — <1-line responsibility>
- **Data & Validators:** `<path/to/file>` — <1-line responsibility>
- **Routes & Integrations:** `<path/to/file>` — <1-line responsibility>

## 5. Security, Tenancy & Operational Constraints
- **Authorization:** <Permission or role required and where access is enforced>
- **Tenant / resource isolation:** <How tenant filtering is enforced on reads/writes>
- **Fail-closed policy & audit:** <What happens when credentials/permissions fail and what is logged>

## 6. Consequential Architectural Decisions

### Decision 1 (`<Topic>`)
- **Chosen:** <1-line confirmed approach>
- **Why:** <Evidence and main trade-off>
- **Alternative rejected:** <Meaningful alternative and why it was not selected>
- **Consequences / revisit trigger:** <Risk or condition that would justify revisiting>
```

### `GLOSSARY.md` (Project Root — Required)

```markdown
# Domain Glossary

Core business and domain terms used across code, UI copy, and documentation.

- **[Term]:** [1-line plain-English definition] *(Module: `<module>`)*
```
