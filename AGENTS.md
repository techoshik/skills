# Skill Authoring & Refinement Guidelines

Follow these rules whenever updating `.agents/skills/lifecycle*/SKILL.md`, `.agents/rules/*.md`, `templates/AGENTS.lifecycle.md`, or `README.md` (including when applying lessons from `lifecycle/00-refine.md`). Every line in a skill consumes context on every run — optimize for **maximum precision in minimum words**.

---

## 1. Canonical Skill Structure (Keep Uniform Across All Skills)

Every `lifecycle*` skill MUST use the same section headings so agents never re-learn layouts across phases:

1. `## 1. Purpose` — One crisp 1–3 sentence paragraph. Never add a duplicate `Core Mental Model` blockquote above it.
2. `## 2. Core Rules` — Short, non-negotiable invariants (1–2 lines each). Use `###` sub-groups only when a skill has 8+ global guardrails (e.g., `lifecycle`).
3. `## 3. Execution Sequence` — The **single home** for step-by-step mechanics and detailed procedures.
4. `## 4. Exit Gate` — `### Pre-Flight Checklist` (yes/no gates) + `### Requesting User Approval (Phase 0 Protocol)`.
5. `## 5. Templates` — Exact file templates under `### \`<file path>\``sub-headings. Omit`§5`completely if the phase produces no file template (e.g.,`lifecycle-build`).

---

## 2. One Fact, One Home (Zero Duplication)

- **Never triplicate rules across `§2`, `§3`, and `§4`:**
  - `§2 Core Rules` states _what_ is non-negotiable.
  - `§3 Execution Sequence` explains _how_ to execute it.
  - `§4 Pre-Flight Checklist` lists ultra-short yes/no checks (≤ 15 words per bullet, zero re-explanation).
- **Never repeat Phase 0 universal rules inside phase skills:** Git safety, `Approved / Changes Requested / Blocked` gate transitions, Change-Discovery Gate mechanics, and full friction-logging rules live in `lifecycle/SKILL.md`. Phase skills reference them briefly (`per Phase 0 Protocol` / `lifecycle §2`) instead of copying them.
- **Keep `05-close.md` single-purpose:** Only the copy-pasteable `Pull Request Title` and `Pull Request Description` belong in `05-close.md` — never duplicate `00-refine.md`, `03-plan.md` traceability, or cleanup-decision boilerplate into it.

---

## 3. Context Economy & Anti-Bloat Rules

- **Kill mega-bullets:** Never write 60–100 word bullets — agents follow the first clause and drop constraints buried in the middle. Split multi-part rules into tight sub-bullets (≤ 20–25 words each).
- **Zero decorative filler:** Never add:
  - Mermaid diagrams inside `SKILL.md` files (agents parse ordered steps faster).
  - Metaphor-only principles (e.g., _Trunk / Branches / Leaves_) that cause agents to print noisy headers — state the concrete operational order instead (e.g., _Goal → Surface Map → One Branch at a Time → Edge Cases_).
  - Filler intro sentences (_"Phase X runs through four steps:"_, _"The primary deliverable is..."_).
  - Empty sections added only for heading symmetry.
- **Rules over giant lookup tables:** Replace repetitive multi-row tables (e.g., a 15-row phase routing matrix) with a short deterministic rule list whenever the logic is uniform.
- **Concrete checks over vague advice:** Replace open-ended prompts (_"think 6 months ahead"_) with concrete, checkable lenses or anti-patterns. Keep stack-specific examples (e.g., Flutter, Firebase) framed clearly with `e.g.` so rules stay portable.
- **Keep user-facing visual cues:** Emojis that help _humans_ scan outputs fast (`🔴 High` / `🟢 Low` blast radius, Discover's `❓` / `❗` / `👉` decision cards) are worth keeping; avoid decorative emojis inside agent prose.

---

## 4. Route Changes to the Right Layer

- **Workflow, phase ordering, human gates, or document templates** → `.agents/skills/lifecycle*/SKILL.md`.
- **Language, framework, architecture, or design-system invariants** → `.agents/rules/<rule>.md` (add a 1-line scan item to `lifecycle-build` §3.3 only for high-impact anti-patterns that linters miss).
- **Always-on universal guardrails** → `templates/AGENTS.lifecycle.md` (keep ultra-short; it loads on every turn in every consumer project).
- **Human overview & install docs** → `README.md`.

---

## 5. Refinement Workflow (Applying `00-refine.md` & Feedback)

1. **Propose before editing:** Present proposed improvements **one by one** (source entry, target file/section, exact change) and wait for user approval before modifying files.
2. **Cross-skill ripple check after edits:** Whenever adding a field, section, or filename change, grep the whole repo to update every consumer (e.g., new Plan header field → Build Re-Anchor step; filename rename → all 6 skills + `README.md` + `templates/AGENTS.lifecycle.md`).
3. **Budget check:** Run `wc -l -w` on edited skills — prefer tightening or replacing existing lines over endlessly appending new paragraphs.
4. **Read-only Git:** Only run read-only Git commands (`git status`, `git diff`, `git log`). Never commit, push, or mutate branches.
