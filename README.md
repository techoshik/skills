# Development Lifecycle Skills

A portable, agentic development system for engineering teams and AI agents, driving features through a disciplined 5-phase sequential pipeline orchestrated by `lifecycle`: **Discover → Design → Plan → Build → Close**.

| Phase               | Skill                | Responsibility                                                                                                                                             | Live Artifact                                           |
| :------------------ | :------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------ |
| **0. Orchestrator** | `lifecycle`          | Status-driven router, dashboard, auto friction log (`One-off` / `Project-specific` / `Framework-wide`), Change-Discovery Gate, Git safety boundary         | `lifecycle/00-status.md`<br>`lifecycle/00-refine.md`    |
| **1. Discover**     | `lifecycle-discover` | Pre-flight research, top-down exploration, 7-lens consequence & cross-module impact pass, `F-N.x` & `Edge Cases`, messy-day scenarios, decisions, glossary | `lifecycle/01-discover.md`                              |
| **2. Design**       | `lifecycle-design`   | 1:1 `F-N` Mermaid workflows, 3 distinct prototypes per UI `F-N`, messy-data & role stress test, design-system parity, two-way visual micro-element audit   | `lifecycle/02-design.md`<br>`lifecycle/02-prototype.html` |
| **3. Plan**         | `lifecycle-plan`     | Single-concern vertical tasks in Create-Before-Read order (with reachable Create entry points), `Rollout Safety` on `🔴 High` tasks, seams, Coverage Map   | `lifecycle/03-plan.md`                                  |
| **4. Build**        | `lifecycle-build`    | Strict task-by-task execution, pre-flight failure-mode check, active diff scrub (primitives, tokens, hooks/`ref.listen`, widget decomposition), test proof | _(Tracked in `00-status.md`)_                           |
| **5. Close**        | `lifecycle-close`    | Integrated `F-N` audit, orphan & boundary check, lean copyable PR summary, permanent docs + `GLOSSARY.md` sync, `00-refine.md` status sync, cleanup gate  | `lifecycle/05-close.md`<br>+ `docs/modules/`            |

---

## Core Operational Invariants

- **Context Hygiene:** Start at `lifecycle/00-status.md`. Load **only** the active phase's skill into the context window (never load all skills simultaneously).
- **Human-First Approval Protocol:** Every phase exit gate and Phase 4 implementation task stops at `In Review` in `lifecycle/00-status.md`. The agent outputs a concise 1–2 sentence summary linking the deliverable (with concrete user verification steps during Build) and asks for explicit approval to advance. **Silence is never approval.**
- **Non-Negotiable Git Safety Boundary:** The agent executes **read-only** Git commands (`git status`, `git diff`, `git log`). **NEVER** run mutating Git commands (`git commit`, `git push`, `git checkout`, `git reset`, `git restore`, `git branch`). All commits, pushes, and branch changes belong exclusively to the human developer.
- **No Persistent Watchers or Daemons:** Never launch persistent background dev servers, watchers, or daemon processes without explicit user direction.
- **Change-Discovery & Mid-Flight Realignment:** Never treat mid-flight behavioral, rule, permission, data, flow, or scope changes as final verbatim. Pause, check gaps, edge cases, and consequences, finalize with the user first, update upstream docs in place (`01-discover.md`, `02-design.md`, or `03-plan.md`), re-approve affected tasks if Plan was already approved, check `git status`, and realign `lifecycle/00-status.md`.
- **Cross-Phase Friction Log:** Never edit `.agents/skills/` or managed `.agents/rules/` directly in consumer projects. Any active phase auto-logs workflow friction, instruction ambiguity, or rule/design-system gaps into `lifecycle/00-refine.md` to be synced in Phase 5 Close and refined centrally in this repository.

---

## Installation & Updates

To install or update the Lifecycle system into target projects:

### Bash / macOS / Linux

```bash
./install-lifecycle.sh /path/to/project
./install-lifecycle.sh --projects-file /path/to/projects-file
./install-lifecycle.sh .
```

_Running with no arguments uses the ignored `.lifecycle-projects` file at the repository root (one project path per line)._

### PowerShell / Windows

```powershell
.\install-lifecycle.ps1 C:\path\to\project
.\install-lifecycle.ps1 -ProjectsFile C:\path\to\projects-file
```

---

## Ownership & Artifact Lifecycle

- **Managed Sections:** Installers replace managed `lifecycle*` skill directories containing `SKILL.md`, manage marked Lifecycle rule sections in `.agents/rules/`, and update the marked block in consumer `AGENTS.md` files. Unrelated skills and text outside managed markers remain untouched.
- **Temporary Lifecycle Directory:** During active development, tracking files (`00-status.md`, `00-refine.md`, `01-discover.md`, `02-design.md`, `02-prototype.html`, `03-plan.md`, `05-close.md`) reside in a temporary `lifecycle/` directory at the project root.
- **Permanent Knowledge & Cleanup Gate:** Upon completing Close, durable architecture and workflows are synchronized into permanent project documentation (`docs/modules/<module>/README.md`, `feature_<name>.md`, and root `GLOSSARY.md`). The agent stops at the **Artifact Cleanup Gate**, allowing the user to explicitly choose whether to **Delete**, **Archive**, or **Keep** the temporary `lifecycle/` directory before manual Git commit.
