<!-- lifecycle:start -->

## Development Lifecycle & Architecture Rules

- **Lifecycle Workflow:** For all module, feature, bugfix, refactor, and architecture work, read `lifecycle/00-status.md` and follow the 5-phase sequential pipeline orchestrated by [`.agents/skills/lifecycle/SKILL.md`](.agents/skills/lifecycle/SKILL.md): **`Discover → Design → Plan → Build → Close`**.
- **Context Hygiene:** Load **only** the active phase's skill (`lifecycle-discover`, `lifecycle-design`, `lifecycle-plan`, `lifecycle-build`, `lifecycle-close`). Never load all skills simultaneously.
- **Human-First Approval Protocol:** Every phase exit gate and Phase 4 build task stops at `In Review` in `lifecycle/00-status.md` for explicit user approval via a 1–2 sentence summary linking the deliverable. Silence is never approval.
- **Change-Discovery Gate:** Never treat mid-flight behavioral, rule, permission, data, flow, or scope changes as final verbatim — pause, check gaps and consequences, and finalize with the user before editing docs or code.
- **Universal Safety Boundaries:**
  - **Read-Only Git:** Only read-only Git commands are allowed (`git status`, `git diff`, `git log`). **NEVER** run mutating Git commands (`commit`, `push`, `checkout`, `reset`, `restore`, `branch`).
  - **No Persistent Watchers or Daemons:** Never launch background dev servers, file watchers, or daemon generators without explicit user direction.
  - **Cross-Phase Friction Log (Auto-Trigger):** Never edit `.agents/skills/` or managed `.agents/rules/` directly in consumer projects. Whenever a gap surfaces in **Upstream Docs** (`01-discover.md` / `02-design.md` / `03-plan.md`), **Skills**, **Rule Files**, or the **Design System Library**, trace the root cause and auto-append an entry to `lifecycle/00-refine.md` in the same turn.
- **Mandatory Architecture Invariants:** All rule files in [`.agents/rules/`](.agents/rules/) are strict, non-negotiable system invariants. Verify compliance on every task before requesting review.
<!-- lifecycle:end -->
