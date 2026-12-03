# Cloud Functions Architecture Rules & Invariants

> [!IMPORTANT]
> **MANDATORY BACKEND RULES — STRICT ENFORCEMENT**
> Creating Cloud Functions for standard CRUD operations is STRICTLY PROHIBITED. All Firestore reads/writes must use Client SDK backed by Security Rules unless satisfying the 5 explicit exception criteria. Production access or deployment requires explicit user authorization; use emulators/dev environments for automated testing.

## 1. Direct Firebase Client SDK First & Permitted Scope
Clients MUST communicate directly with Firestore and Firebase Storage via Client SDK protected by server-side `firestore.rules`.
- **CRUD Wrappers Prohibited:** Cloud Functions MUST NOT be created or used for standard get/set/update/delete operations or pass-through database wrappers.
- **The 5 Strict Exceptions:** A Cloud Function callable, HTTP endpoint, or background trigger is ONLY permitted when fulfilling one of the following criteria:
  1. *Atomic Counters:* Gap-free, sequential human-readable numbers (e.g. order/invoice numbers) where client-side generation risks collisions.
  2. *Private Secrets:* Operations requiring hidden credentials (e.g. payment processors, external identity/SMS providers).
  3. *Privileged Lifecycle Locks:* Operations freezing immutable snapshots across multiple collections upon state transitions.
  4. *Asynchronous System Triggers:* Background event listeners (storage upload processing, malware scanning, webhooks).
  5. *Complex Aggregations:* Multi-document batch processing exceeding Security Rules limits (10 `get()` calls).

## 2. Strict Model Adherence & Remote Contract Literals
- **Module Source of Truth:** Backend module models represent the absolute source of truth. Incoming request objects (DTOs) MUST strictly map into internal module models.
- **Reject Unknown Fields:** Backend models and validators MUST explicitly reject unknown or caller-controlled lifecycle/tenant fields. Silently ignoring or passing through unvalidated payload fields is STRICTLY PROHIBITED.
- **Ban on Raw Contract Literals & Centralized Constants:** External contract names, callable names, request payload keys, Firestore/Storage paths, persisted collection names, and persisted field names/statuses MUST live once in the module's dedicated `<module>_constants.ts` file.
  - Raw string literals in Firestore reads, writes, collection queries (`.where()`, `.orderBy()`, `.select()`, `.collection()`, `.collectionGroup()`), or callable handlers are STRICTLY PROHIBITED.
  - **Runtime Constant Companion Law:** Whenever a TypeScript union type is declared for persisted entities, fields, or statuses (`type Status = "pending" | "completed"`), runtime `static readonly` constants (or `as const` values) MUST be defined in `<module>_constants.ts`. Pure type-only unions for persisted values are forbidden because they force query code into raw string literals.
  - Map remote records at the repository boundary; typed models MUST NOT permit direct snapshot-property access with raw field-name strings.
- **Static Model Constants:** Static constants in `*_constants.ts` and `*_models.ts` MUST be declared as `static readonly`, never mutable `static`.
- **Node Runtime:** Active Node runtime MUST be `nodejs22` in `firebase.json` and engine `"22"` in `functions/package.json`.

## 3. Multi-Tenancy & Authorization (Admin SDK Security)
- **Admin SDK Bypasses Security Rules:** Firestore Security Rules DO NOT protect Admin SDK operations. Every callable, trigger path, and background job MUST perform its own explicit authorization and tenant check before any read or write.
- **Authentication != Tenant Access:** The actor's identity, tenant identifier (e.g. `tenantId`), role, permissions, and session MUST ALWAYS be derived from the trusted authenticated server context (`context.auth`). Client-supplied tenant IDs or user roles in payloads MUST NEVER be trusted.
- **Tenant Isolation:** Every tenant-scoped record has one immutable owning tenant. Cross-tenant access MUST fail closed immediately.
- **Backend-Only Records:** Backend-only collections and records MUST NEVER be client-readable or exposed to client SDKs.
- **Pure Validation Before Side Effects:** Input and module validation MUST execute prior to initiating any protected side effects, external API calls, or database writes.

## 4. Separation of Concerns & Single Repository Contract
- **Use Cases vs Repositories:** Multi-step business orchestration, authorization, and validation belong in deep Use Cases (`use_cases/`) or the cohesive module boundary (`deep_modules.md` §3 — never create shallow 1-call pass-through `use_case` wrappers). Callable handlers act only as thin dispatchers; repositories handle data access and persistence via Firebase Admin SDK.
- **Dedicated Mappers & Strict File Responsibility:** Every module MUST place DTO, JSON, and Firestore mapping functions in `<module>_mappers.ts` (and models/DTOs in `<module>_models.ts`). Defining model/DTO classes, mapper functions, or helper classes inline inside `<module>_repository.ts`, `use_cases/`, or `<module>_functions.ts` is STRICTLY PROHIBITED.
- **Centralize Reusable Helpers (`core/` First):** Before creating any new mapper, formatter, validator, or utility function, inspect `functions/src/core/` (`core/mappers/`, `core/utils/`, `core/errors/`, `core/adapters/`). Any generic helper usable by 2+ modules MUST be placed in `core/` — copy-pasting helper or mapping logic across modules is STRICTLY PROHIBITED.
- **Single Repository per Module:** All Firestore reads/writes for a module MUST belong to its single `<module>_repository.ts`. Creating sibling `*_lookup.ts`, `*_store.ts`, `*_reader.ts`, or `*_writer.ts` files is STRICTLY PROHIBITED.
- **Cross-Module Access:** Cross-module workflows MUST consume the other module's public `index.ts` boundary or compose injected repository interfaces. Direct Firestore access across module boundaries is STRICTLY PROHIBITED.
  - **Strict Barrel Import Boundary:** All cross-module access MUST import strictly from the target module's `index.ts` boundary (selective named exports + concise docstrings only—never `export *`, never leaking concrete repository classes or raw constants); read only `index.ts` when integrating a sibling module. Deep imports into another module's internal files (`from '../<module>/<module>_models'` or `from '../<module>/<module>_repository'`) are STRICTLY PROHIBITED.
  - **Circular Evaluation Prevention:** Sibling files within the same module import directly from each other (e.g., `./<module>_models`), never through their own `index.ts`. In `index.ts`, types and models MUST be exported *before* callable functions or managers to guarantee zero runtime circular-evaluation glitches.
  - **Strict Snake_case Naming:** All module files (except `index.ts`) MUST follow the invariant `<module>_<type>.ts` (`_models.ts`, `_mappers.ts`, `_repository.ts`, `_functions.ts`, `_constants.ts`), banning dot notation (`.models.ts`, `.repository.ts`).

## 5. Transport vs. Persistence Separation
- **Firestore Persistence:** Persist `DateTime` as Firestore Admin SDK `Timestamp`. Server timestamps MUST be used for create/update/delete metadata.
- **Callable Transport:** Callable request and response contracts MUST be strictly JSON-compatible and MUST NEVER accept or return raw Admin SDK objects (such as `Timestamp`).
  - Use JSON shape `{seconds, nanoseconds}` for timestamp values at the callable boundary.
  - Normalize incoming values to UTC before persistence.
  - Serialize outgoing Firestore timestamps back to the agreed JSON shape.
- Invalid timestamps or protected enum values MUST yield typed validation failures—NEVER permissive fallback defaults or server current time.
- **Cross-Boundary Event Schemas & Implicit `v1` Versioning:** Define explicit request/response, trigger, and async event contracts in `<module>_commands.ts` / `<module>_models.ts`. Initial (`v1`) payloads and symbols MUST stay unversioned by default (never hardcode `v1` or require `schemaVersion: 1` across existing files; omitted `schemaVersion` is treated as `v1`). Introduce an explicit version (`v2`, `v3`, or `schemaVersion: 2`, `3`...) ONLY on breaking changes while older clients or queued jobs remain live—route active versions explicitly and fail closed on unsupported versions.

## 6. Concurrency, Atomicity & File-Size Thresholds
- **Multi-Document Writes:** MUST use atomic operations (Transactions via `runTransaction`, Batched Writes via `batch.commit()`) to prevent partial failures.
- **Optimistic Concurrency:** Updates to mutable entities where concurrent writes are possible MUST utilize optimistic concurrency (e.g. version or revision checks) to prevent lost updates from concurrent writers.
- **Idempotency:** Non-idempotent operations MUST implement idempotency keys or transaction checks to prevent duplicate execution.
- **File-Size Thresholds (single definition — every lifecycle skill and template refers here):**
  - *Evaluate threshold — 900 lines:* A handwritten backend file above this MUST be evaluated for a split along natural module seams (separate use cases, dedicated validators, modular adapters) before more code is added.
  - *Hard limit — 1000 lines:* A handwritten backend file MUST NOT exceed this. If a task would cross it, split first, or record a user-approved exception in `lifecycle/01-discover.md` (under `## 4. Key Decisions & Rationale`).

## 7. Error Handling, Logging & Secrets
- **Safe Error Mapping:** Map module and technical errors once to safe `HttpsError` responses at the callable boundary. Raw database exceptions, stack traces, storage errors, or internal service errors MUST NEVER be returned to clients.
- **Information Leakage:** Secrets, tokens, credentials, PII, and protected internal decisions MUST NEVER appear in client error responses or operational logs.
- Use structured, minimal operational logs with sensitive data masked or omitted.
- **TypeScript Lint & Line-Length Compliance:** Run the functions linter and TypeScript build (`npm --prefix functions run check`) before every hand-off. Fix all lint errors and line-length violations (wrap long lines cleanly instead of disabling ESLint rules).

## 8. Folder Structure (`functions/src`)
- **`core/`**: Infrastructure, middleware, auth resolution, shared persistence helpers, `mappers/` (shared Firestore `Timestamp`, JSON, and DTO serialization helpers), `utils/` (pure stateless cross-module helpers), `adapters/` (single canonical home for external third-party SDK/API `<capability>_adapter.ts` wrappers so any module can reuse them), and base `PlatformFailure` errors.
- **`modules/<module_name>/`**: Module-driven backend services:
  - `<module>_models.ts`: Schemas and payload DTOs. Constants must be `static readonly`.
  - `<module>_mappers.ts`: Dedicated DTO ↔ domain model ↔ Firestore/JSON mapping functions.
  - `<module>_constants.ts`: Collection names, field names, callable names, query constants.
  - `use_cases/`: `<verb>_<noun>_use_case.ts` containing business rules, authorization, and validation.
  - `<module>_repository.ts`: Abstract repository interface (`export interface <Module>Repository`) and data-access implementation handling Firestore `get`, `set`, transactions, and batches.
  - `<module>_validators.ts`: Pure validation functions and schemas.
  - `<module>_commands.ts`: Callable request/response contracts and payload readers.
  - `<module>_functions.ts`: HTTP/Callable entry points parsing requests and dispatching to Use Cases.
  - `index.ts`: Sole public module boundary using selective named exports (`export type { ... }`, `export { ... }`) with concise docstrings to expose only public-facing interfaces, models, and callable entry points so external callers rely solely on `index.ts` (never `export *`, never export concrete repositories or raw `<module>_constants`).
