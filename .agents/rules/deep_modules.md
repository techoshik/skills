# Deep Modules & Boundary Contracts Rules

> [!IMPORTANT]
> **MANDATORY ARCHITECTURAL RULES — STRICT ENFORCEMENT ACROSS FRONTEND & BACKEND**
> These invariants govern both Flutter client code and backend Cloud Functions. Shallow pass-through abstractions, leaking private module internals, cross-module database querying, and reading generated files are STRICTLY PROHIBITED.

---

## 1. Public Boundary Contract Law (`<module>_contract`)
Every module MUST expose a single, explicit, **self-contained** public contract file—named `<module>_contract` (`<module>_contract.dart` in Flutter, `<module>_contract.ts` in Cloud Functions, or the module's public interface file in other stacks)—that serves as the sole gateway for external callers:
- **Self-Sufficient Abstract Interfaces (Not Blind Barrel Re-Exports):** `<module>_contract` MUST declare explicit abstract interfaces, typed request/response shapes, read/intent providers, and concise 1-line doc comments (capabilities, inputs, return/failure types, invariants) so callers and AI agents understand how to consume the module **without opening its internal files**.
- **Hide Implementation Plumbing:** Re-exporting concrete repositories (`Firebase*Repository`), internal UI screens/layouts, raw `<module>_constants`, internal cache mutators (e.g. `upsertLocal`, `unlinkCategoryLocal`), or private use cases from `<module>_contract` is STRICTLY PROHIBITED.
- **Contract-First Context Law (Token Hygiene):** When reading or integrating with a sibling module, AI agents MUST read **only** `<module>_contract` (and `docs/modules/<module>/`) first—never load internal repositories, use cases, controllers, or widgets of another module unless modifying that module's own internals.
- **Frontend (Flutter):** External features and modules MUST consume only `modules/<module>/<module>_contract.dart` (replaces separate `<module>_providers.dart`). Directly importing `features/`, internal controllers, or internal `use_cases/` across module boundaries is STRICTLY PROHIBITED.
- **Backend (Cloud Functions / Microservices):** External modules MUST consume only `modules/<module>/<module>_contract.ts` (or `index.ts` re-exporting it). Deep imports into `src/internal/`, `src/helpers/`, `src/adapters/`, or `use_cases/` are STRICTLY PROHIBITED.

---

## 2. Cross-Module Direct Database Access Ban
A module strictly owns its database collections, tables, and documents.
- **No Direct Remote Queries:** Module $B$ MUST NEVER reach into Module $A$'s database collection or table directly (e.g. `FirebaseFirestore.instance.collection('users')` called from `order_service` is STRICTLY PROHIBITED).
- **Contract Access Only:** Cross-module data workflows MUST consume the owning module's public repository contract or public callable interface.
- **Schema Isolation:** If Module $A$'s internal database schema changes, zero external modules should require code modifications.

---

## 3. Anti-Shallow Pass-Through Invariant
A module or class MUST provide substantial internal capability behind its interface. Shallow wrappers that merely pass calls through are banned.
- **No Pass-Through Wrappers or Micro-Use-Cases:** If a class, `use_case`, helper, provider, or function does nothing beyond a trivial guard/role check and forwarding parameters to an underlying repository method without multi-step orchestration, state transformation, or rollback, creating that extra wrapper file is STRICTLY PROHIBITED. Consolidate simple single-step CRUD, status toggles, and soft deletes inside the deep module/repository behind `<module>_contract`.
- **No Layer-Cake Fragmentation:** Avoid splitting a simple vertical capability across 5 boilerplate files (`controller -> service -> manager -> adapter -> repository`) where each layer only forwards calls. Reserve separate `use_cases/` files strictly for genuine multi-step workflows (e.g. file upload + persistence write + rollback cleanup).

---

## 4. Intent-Driven Interfaces & Boundary Testing
Interfaces MUST expose high-level business *intents*, hiding multi-step procedural coordination deep inside the module.
- **Single Intent Dispatch:** An interface should accept what the user or system wants to achieve (e.g. `checkout({ cartId, paymentMethodId })`), rather than forcing callers to orchestrate sequential procedural steps (`validateCart()`, `reserveStock()`, `calculateTax()`, `executePayment()`, `clearCart()`).
- **Deep Failure Handling:** Validation, concurrency guards, atomic locks, rollback policies, and error recovery MUST be encapsulated deep inside the module—never leaked to the caller.
- **Test at the Deep Boundary:** Prefer behavioral tests exercising `<module>_contract` / abstract module interfaces (with fake boundary doubles) over brittle mock-heavy unit tests wired to shallow internal layers.

---

## 5. Part-File & Generated Code Blindfold (AI Context Protection)
Generated files exist solely as opaque build artifacts for compilers and bundlers.
- **The Blindfold Rule:** AI Agents MUST NEVER open, read, edit, or debug generated files (`*.g.dart`, `*.freezed.dart`, `*.pb.dart`, generated ORM/OpenAPI clients) directly.
- **Handwritten Source of Truth:** Agents inspect and modify only handwritten source files. All serialization, copyWith, and equality logic is generated automatically via build tools (`dart run build_runner build` / `npm run build`).
- **Line Limit Exemption:** All generated files are exempt from file-size thresholds.

---

## 6. Deep Repositories & Functional Error Boundaries
Repositories MUST perform deep data handling and boundary defense before returning results.
- **Clean Domain Entities:** Repositories MUST return domain models or immutable entity objects. Returning raw database cursors, `DocumentSnapshot`, or unparsed HTTP payloads across layer boundaries is STRICTLY PROHIBITED.
- **No Leaked Persistence Exceptions:** Repositories MUST catch network, timeout, and database exceptions at the boundary and map them to domain failures (e.g. returning `Either<PlatformFailure, T>` via `fpdart` in Flutter, or structured domain errors in backend services). Unhandled database exceptions must never leak to controllers or UI.
