---
name: lifecycle-build
description: Implement approved tasks one at a time, enforce actionable rule checks, perform active diff scrubs and risk-based verification, and halt for human review after every task (Lifecycle: Phase 4 — Build).
---

# Phase 4 — Lifecycle Build

## 1. Purpose

Implement `lifecycle/03-plan.md` strictly **one task at a time**, actively checking every `Verify` rule, proving with real test runs, and stopping for explicit human approval after every task.

---

## 2. Core Rules

- **Strict Single-Task Scope:** Implement only the active task's approved `C-N` changes and target files — never touch files for later tasks while awaiting review. On unexpected flaws, halt and run the In-Flight Plan Amendment Protocol; on new behavioral/scope requests, run Change-Discovery Gate (`lifecycle` §2).
- **System Ownership (No Speculative Forks):** When an architectural gap surfaces mid-build, never ask open-ended *"A or B?"* questions. Evaluate trade-offs and propose **one concrete, settled correction** via the In-Flight Plan Amendment Protocol.
- **Re-Anchor & Inspect First:** Re-read the active task in `03-plan.md`, read target files in full (not snippets), and `grep` immediate callers/routes before editing — never rely on memory across tasks.
- **Actionable Rule Verification:** Verify **every `- Verify <condition> (<file> — <Section>)` bullet** under `Agent Verification` before coding and before handoff.
- **Red-Green Proof & Honest Evidence:** Prove the failing seam first (Red) and passing test after (Green) for bugfixes and new logic. Never claim a check passed unless executed — report unexecuted suites as `Not Run` and separate pre-existing baseline failures from new regressions.
- **Active Pre-Handoff Diff Scrub:** Actively scan `git diff` per §3.3 before requesting review — never eyeball passively.
- **Propose Improvements, Never Sneak Them In:** Share quality, performance, or security improvements in chat, but never implement unapproved extras.
- **Auto Friction Logging (`lifecycle/00-refine.md`):** Append an entry (`One-off | Project-specific | Framework-wide`) immediately whenever a rule conflicts with reality, a task spec is ambiguous, a repeatable defect pattern emerges, or an in-flight amendment is needed.

---

## 3. Execution Sequence

### 3.1 Step 1 — Re-Anchor, Inspect & Pre-Flight Check

1. **Re-Anchor to Active Task:** Read `00-status.md` and `03-plan.md`. Identify the active `In Progress` (or next `Todo`) task and re-read its **Blast Radius**, **Rollout Safety** (if any), **Seam Note** (if any), **Changes** (`C-N`), **Agent Verification**, and **User Verification**.
2. **Inspect Callers & Baseline:** Read sibling modules via `index.dart` / `index.ts` only (`deep_modules.md` §1); read target files in full inside the modified module, `grep` immediate callers/routes, and run read-only `git status` (plus baseline tests if failures are suspected).
3. **Pre-Flight Failure-Mode Check (Complex UI, State Sync, or Dual-Engine Tasks):**
   - *Focus & Modal Lifecycle:* Does opening/closing a dialog/drawer or parent rebuild preserve input focus and selection?
   - *Writer/Reader Parity:* Do writers, resolvers, and persistence layers use identical key formats and enums?
   - *Closure & Ref Freshness:* Do callbacks read live state/refs after add, reorder, or delete mutations?
   - *Widget Tree Stability:* Can typing or state updates filter out, re-key, or unmount the focused widget?
   - *Cross-Engine Single Source of Truth:* Do dual renderers (e.g., interactive UI + export/print) share the same domain constants and enums?

### 3.2 Step 2 — Implement Minimal Compile-Clean Slice

1. **Write Minimal Coherent Changes:** Implement only the active task's `C-N` items, reusing existing utilities. Keep the codebase buildable and testable after every task.
2. **Enforce Every `Verify` Bullet:** Satisfy every `- Verify` line under `Agent Verification` with zero unapproved deviations.
3. **In-Flight Plan Amendment Protocol (Mid-Build Discoveries):**
   - *Halt:* Stop coding immediately — never silently diverge from `03-plan.md`.
   - *Propose One Correction:* Share verified evidence, why the plan fails, and one settled fix in chat.
   - *Get Approval & Sync:* Wait for explicit approval, then update `03-plan.md` (plus `01-discover.md` / `02-design.md` if flows changed) and sync task titles/anchors in `00-status.md`.

### 3.3 Step 3 — Active Verification, Diff Scrub & Serial Handoff

1. **Run Every `Agent Verification` Item:**
   - Check every `- Verify` bullet against the actual diff.
   - Run the project linter/analyzer (e.g., `flutter analyze`, ESLint) and fix all warnings — never disable lint rules to hide violations.
   - Run all automated test commands and confirm Red-Green proof.
2. **Active Pre-Handoff Diff Scrub (`git diff` — Scan, Don't Eyeball):**
   - **Hygiene:** Zero accidental whitespace edits, leftover `console.log`/`print`/`debugger`, unused imports, or temporary mocks.
   - **Design System Tokens (`.agents/rules/design_system.md`):** Zero raw numeric `EdgeInsets`, `SizedBox(width/height: <n>)`, `Icon(size: <n>)`, custom `TextStyle(...)`, raw `Color(0x...)`/`Colors.*`, or `.withValues(alpha:)`/`.withOpacity()`. If a token/widget is missing, **ask first**.
   - **Prohibited Primitives & Canonical Chrome (per `.agents/rules/`):** Scan for primitives linters miss (e.g., in Flutter):
     - Raw dialogs (`showDialog`, `AlertDialog`), raw navigation (`Navigator.of(context)`), or action buttons placed inside dialog `content` instead of `actions`.
     - Raw buttons (`TextButton`, `ElevatedButton`, `FilledButton`), deprecated dropdowns (`DropdownButton*` — use `DropdownMenu<T>`), or raw loading/empty/error widgets (`CircularProgressIndicator`, ad-hoc `Column`s).
     - Banned base classes (`StatefulWidget`, standalone `HookWidget`), bespoke scaffold top bars, or inline body drawers.
   - **Hook, `build()` Ordering & Reactive Side Effects (UI tasks per `.agents/rules/`):**
     - All `ref.watch`, `ref.listen`, and `use*` hooks run unconditionally at the top of `build()` before any early returns.
     - Canonical member order: constructors/static `show` → `final` fields → public getters/methods → `build()` → private helpers.
     - Never imperatively `await` controller mutations + check `context.mounted` in widget callbacks for toasts/dialogs/navigation — react via `ref.listen` on `AsyncValue` operation fields.
   - **Single-Responsibility Widget Decomposition (UI tasks):** Split distinct UI sections (filter bar, list/board, header, empty state, item card) into focused same-file private widgets (Tier 1); extract reusable widgets to `modules/<module>/widgets/` (Tier 3) or `core/widgets/` (Tier 4).
   - **Deep Module & Index Boundary Hygiene (`.agents/rules/deep_modules.md`):** Selective named exports with docstrings in `index.*` exposing only public contracts (never concrete `Firebase*Repository`, raw `<module>_constants`, internal screens, or cache mutators like `upsertLocal`); zero thin pass-through `use_case` wrappers.
   - **Mappers, Models & Shared Helpers:** Zero model/DTO, mapper, or helper definitions inside repos, `use_cases/`, or `*_state.*` (place in `models/`, `<module>_mappers.*`, or `core/`); zero copy-pasted cross-module helpers.
   - **Centralized Constants:** Zero raw string literals in DB queries or transport payloads — consume `<module>_constants`.
   - **Plain-Language Copy:** Zero developer or corporate jargon in titles, buttons, hints, toasts, or errors.
3. **Halt for Human Review (Serial Gate):**
   - Set the task row to `In Review` in `00-status.md` (never `Done` before approval).
   - Stop calling tools and post a concise summary linking `[03-plan.md](03-plan.md)` with: (a) `Verify` checks & linter/test results, and (b) exact `User Verification` steps. Wait for explicit approval.

---

## 4. Exit Gate

### Pre-Flight Checklist

Before requesting user review, verify:
- **Scope Implemented:** All approved `C-N` changes across target files are complete and compile-clean.
- **Every `Verify` Check Confirmed:** Every `- Verify` bullet under `Agent Verification` confirmed with zero unapproved deviations.
- **Linter & Tests Passed:** Project linter and all `Agent Verification` test commands executed and passed.
- **Active Diff Scrub Clean:** Diff actively scanned per §3.3 with zero defects.
- **Status Updated:** Active task row in `lifecycle/00-status.md` is set to `In Review`.

### Requesting User Approval (Phase 0 Protocol)

Follow Phase 0 Protocol (`lifecycle` §3.3) and Change-Discovery Gate (`lifecycle` §2) on feedback. On `Approved`, mark the task `Done` in `00-status.md` and advance to the next `Todo` task — or load `lifecycle-close` once all Phase 4 tasks are `Done`.
