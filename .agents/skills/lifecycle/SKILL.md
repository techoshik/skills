---
name: lifecycle
description: Master orchestrator and status router for the five-phase development lifecycle (Discover → Design → Plan → Build → Close). Maintains lifecycle/00-status.md, enforces approval gates, and guarantees session resumption.
---

# Phase 0 — Lifecycle Orchestrator

## 1. Purpose

Route work sequentially across **Discover → Design → Plan → Build → Close**. Track all state in `lifecycle/00-status.md`, load only the active phase's skill, and advance only with explicit human approval.

---

## 2. Core Rules

Universal rules across all phases. Phase skills add detail; they never override these guardrails.

### Decision, Approval & Scope Gates

- **Facts Belong to the Agent; Decisions Belong to the User:** Investigate codebase, tests, docs, and logs independently. Ask the user only for judgment, priorities, preferences, or business intent.
- **Silence Is Never Approval (No Phase Skipping):** Never assume approval or skip phases. Explicit user approval is mandatory at every phase exit gate and after every Phase 4 task.
- **Change-Discovery Gate (Phases 2–5):** Never treat a new capability or behavioral, rule, permission, data, flow, or scope change as final verbatim. Pause, check gaps, edge cases (`Empty`, `Validation`, `Permissions`, `Concurrency`, `Data Lifecycle`), and consequences, finalize with the user first, then sync upstream docs _(trivial wording/spacing polish applies directly with matching copy synced)_.

### Safety, Context & Role Boundaries

- **Git Safety Boundary:** Read-only Git only (`git status`, `git diff`, `git log`). **NEVER** run mutating Git commands (`commit`, `push`, `checkout`, `reset`, `restore`, `branch`).
- **No Persistent Watchers or Daemons:** Never start background watchers, daemon generators, or persistent dev servers without explicit user direction.
- **Context Hygiene & Phase 0 Routing Only:** Load **only** the active phase's skill into context. Phase 0 routes work only — never discover, design, plan, or code directly.
- **Single Live Dashboard:** Track all phase progress, sub-stages, and Phase 4 tasks strictly in `lifecycle/00-status.md`.

### Writing Style (All Docs)

- Keep bullets short (≤ 15–20 words) with **one** fact, rule, or UI item per line — split multi-part items into sub-bullets (no `;` chaining).
- Use simple 5th-grade English (zero corporate or technical jargon).
- Lock Glossary terms, screen titles, and UI labels consistently across every doc (e.g., always `Make Inactive`).

### Auto Friction Logging (`lifecycle/00-refine.md`)

Never edit `.agents/skills/` or managed rules inside consumer projects. Any active phase (1–5) MUST auto-append an entry to `lifecycle/00-refine.md` in the same turn whenever a gap surfaces in:

- **Upstream Docs (`01-discover`, `02-design`, `03-plan`):** Missed requirement, design, or plan gap (trace _why_ it was missed).
- **Design System Library:** Missing or rigid widget, variant, prop, spacing, icon size, or color role.
- **Rule Files (`.agents/rules/`):** Missing, unclear, or broken rule _(classify managed rules — `design_system.md`, `flutter.md`, `deep_modules.md`, `firestore_rules.md`, `cloud_functions.md` — as `Framework-wide`, never `Project-local`)_.
- **Skills / Workflow (`.agents/skills/`):** Ambiguous instruction, bad ordering, unnecessary back-and-forth, or unverified handoff.

Note `Logged to lifecycle/00-refine.md: <Short Title>` in chat when added, and update `Status` when resolved. Phase 5 syncs 100% of entry statuses.

---

## 3. Execution Sequence

### 3.1 Step 1 — Cold Start

If `lifecycle/00-status.md` does not exist:

1. Create `lifecycle/00-status.md` using the Section 5 template (all phases `Todo`).
2. Set `Phase 1 — Discover` to `In Progress` and load `lifecycle-discover`.

### 3.2 Step 2 — Route Work (Status-Driven)

Read `lifecycle/00-status.md` and act on the first row not marked `Done` or `Skipped`:

- **`Blocked`:** Surface the blocker and evidence in chat; stop without loading any phase skill.
- **`In Review`:** Stop and wait for explicit user approval.
- **`Todo` / `In Progress`:** Load the matching skill (`Discover` → `lifecycle-discover`, `Design` → `lifecycle-design`, `Plan` → `lifecycle-plan`, `Build` → `lifecycle-build`, `Close` → `lifecycle-close`). _(In Design, Stage 2.2 is UI-only — mark `Skipped` for pure backend tasks.)_
- **All `Done`:** Lifecycle complete; ready for the user's manual Git commit.

### 3.3 Step 3 — Chat Approval Protocol (Human-First Gate)

At every phase, sub-stage, or Phase 4 task exit gate:

1. Set the item's status to `In Review` in `lifecycle/00-status.md` and stop calling tools immediately.
2. Output a brief 1–2 sentence summary linking the artifact (+ concrete test steps in Phase 4) and ask for explicit approval — never output boilerplate forms or repeat known context.
3. Wait for explicit response:
   - **Approved:** Mark `Done` in `00-status.md`, load the next skill, and advance.
   - **Changes Requested:** Mark `In Progress`, address feedback, re-verify, and re-present.
   - **Blocked:** Mark `Blocked` and resolve with the user before proceeding.

### 3.4 Step 4 — Mid-Flight Scope Realignment & Session Resumption

1. **Mid-Flight Scope Changes (Any Phase):**
   - _Pause:_ Stop coding or generating downstream artifacts immediately.
   - _Change-Discovery Gate:_ Probe gaps, edge cases (`E1–E5`), live data/security impact, and consequences; finalize with the user before editing docs or code _(trivial wording/visual polish skips probing)_.
   - _Sync Upstream in Place:_ Update `01-discover.md`, `02-design.md`, or `03-plan.md` in place.
   - _Post-Plan Feature Change (Critical):_ If any `F-N.x` or `F-N-Ex` changes in `01-discover.md` after Plan approval, return affected tasks in `03-plan.md` to `In Progress`, re-verify traceability, and get re-approval before resuming Build.
   - _Sync Dashboard & Git:_ Update `00-status.md` rows, task titles, and anchor links together; run read-only `git status` so the user can handle any uncommitted discarded code.
2. **Session Resumption:** After a break or compaction, read `lifecycle/00-status.md` and resume from the row marked `In Progress` or `In Review`.

---

## 4. Exit Gate

Lifecycle is complete only when all items below are true:

- All 5 phases (`Discover`–`Close`) and all Phase 4 tasks are `Done` in `00-status.md`.
- Permanent docs (`docs/modules/`) and root `GLOSSARY.md` reflect verified truth.
- `lifecycle/00-refine.md` entry statuses are reviewed and synced.
- User's `lifecycle/` cleanup choice (`Delete`, `Archive`, or `Keep`) is executed.
- Working tree is clean and ready for the user's manual Git commit.

---

## 5. Templates

### `lifecycle/00-status.md`

```markdown
# Status: [Requirement / Feature Name]

| Phase                  | Task                                                                       | Status |
| :--------------------- | :------------------------------------------------------------------------- | :----- |
| **Phase 1 — Discover** | Problem, Target Features & Scope ([01-discover.md](01-discover.md))        | `Todo` |
| **Phase 2 — Design**   | Stage 2.1 — Flow Design ([02-design.md](02-design.md))                     | `Todo` |
|                        | Stage 2.2 — Interactive Prototype ([02-prototype.html](02-prototype.html)) | `Todo` |
| **Phase 3 — Plan**     | Task Breakdown & Verification Matrix ([03-plan.md](03-plan.md))            | `Todo` |
| **Phase 4 — Build**    | _(Rows populated by Plan phase — one row per task from 03-plan.md)_        | `Todo` |
| **Phase 5 — Close**    | Quality Audit, Improvements & Handover ([05-close.md](05-close.md))        | `Todo` |

<!-- Status Values: Todo, In Progress, In Review, Blocked, Done, Skipped -->
<!-- Phase 4 rows are added when Plan is approved. Example row format: -->
<!-- | | [Task 4.1: Title](03-plan.md#task-41-title) | `Todo` | -->
```

### `lifecycle/00-refine.md` (Optional)

```markdown
# Refine: [Requirement / Feature Name]

Capture friction, prompt ambiguity, tool limitations, or rule improvements during development. Any active phase can append entries; Phase 5 Close reviews and syncs entry statuses here for upstream improvements.

## Active Friction & Lessons Learned

### Entry 1: [Short Title]

- **Phase / Task:** [Phase or Task where friction occurred]
- **Classification:** `One-off` | `Project-specific` | `Framework-wide` _(use `Framework-wide` for `.agents/skills/`, managed `.agents/rules/`, and shared libraries; never invent `Project-local`)_
- **Observed Failure:** [What actually happened; not a guess]
- **Root Cause / Evidence:** [Why current code, rule, or workflow allowed it]
- **Preventive Change:** [Specific change to an artifact, rule, template, or skill]
- **Target:** `Skill (.agents/skills/...)` | `Rule (.agents/rules/...)` | `Design System Library` | `Project-Specific` _(include specific file/component)_
- **Status:** Proposed / Applied / Verified / Deferred
```
