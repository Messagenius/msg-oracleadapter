# Oracle Parse Adapter - Oracle 19c Compatibility Plan

The objective is to progressively make the adapter compatible with **Oracle Database 19c**, following a **three-milestone plan** with **strict scope control and minimal changes per milestone**.

Each milestone is intended to be delivered as a **separate merge request**, executed **one at a time**.

If optimizations or architectural improvements are identified, **they must be documented not implemented**, unless explicitly requested in Milestone 3.
Such optimizations or out of scope tasks, if identified, need to be documented in the following files:
 - **TODO-Milestone3.md** for the optimizations that are in line with this compatibility refactoring, but not in the milestones 1 and 2
 - **TODO-Optimizations.md** for the optimizations that are not in the scope of this compatibility refactoring

---

## Overall Context

- The adapter stores Parse objects using **Oracle SODA** as JSON documents.
- Oracle 19c **does not support native JSON SQL column types** for SODA (`sqlType: 'JSON'` causes ORA-40636).
- Oracle 19c **does support SODA collections backed by BLOB or CLOB**.
- The adapter uses **SODA QBE (Mongo/JS-style querying)**, not SQL/JSON.
- The goal is **compatibility first**, **coverage second**, **optimization last**.

---

## Milestone Summary (High-Level)

- Milestone 1 — Baseline Compatibility - Make the adapter **run successfully on Oracle 19c** with minimal changes, accepting functional compromises and documenting them.
- Milestone 2 — Feature Coverage - Incrementally support additional Parse features that are feasible on Oracle 19c **without changing the storage model**.
- Milestone 3 — Optimizations - Improve performance and robustness **without altering external behavior**, documenting any deeper architectural ideas instead of implementing them.

Following a detailed plan for each milestone.
AI: Proceed only once you have received the detailed milestone plan below. Ask question on each step when necessary. Identify planning mistakes if any.

---

## Milestone 1 — Baseline Oracle 19c Compatibility

### Goal
Make the adapter **start, bootstrap schema, and perform basic CRUD** on Oracle 19c with the **smallest possible code change**.

Functional compromises are acceptable and must be documented.

### Tasks
1. Identify and remove all assumptions about **native JSON SQL column types**.
2. Modify SODA collection creation so content columns use **BLOB or CLOB**, compatible with Oracle 19c.
3. Ensure Parse can:
   - start successfully
   - create required system collections
   - perform basic create / read / update / delete operations
4. Accept that some Parse features will not work (e.g. geo queries).
5. Create or update a Markdown documentation file listing:
   - unsupported Parse features
   - known limitations
   - explicit non-goals of Milestone 1

### DO NOT (Milestone 1)
- ❌ Do not rewrite queries to SQL
- ❌ Do not refactor query logic
- ❌ Do not optimize performance
- ❌ Do not attempt to support all Parse operators
- ❌ Do not introduce new dependencies
- ❌ Do not require database-side configuration changes

### Deliverables
- Minimal code diff
- Documentation of known incompatibilities

---

## Milestone 2 — Feature Coverage Improvements

### Goal
Extend compatibility to cover **additional Parse query operators and field types** that are realistically supportable on Oracle 19c.

### Tasks
1. Review limitations documented in Milestone 1.
2. Implement support for **low-risk, feasible features** using the existing SODA + QBE model.
3. Clearly distinguish:
   - newly supported features
   - still unsupported features
4. Update documentation accordingly.

### DO NOT (Milestone 2)
- ❌ Do not change the storage model
- ❌ Do not introduce SQL-based querying
- ❌ Do not add performance optimizations
- ❌ Do not remove or weaken existing limitations without documentation
- ❌ Do not introduce breaking changes

### Deliverables
- Incremental code changes
- Updated documentation

---

## Milestone 3 — Optimizations and Refinements

### Goal
Improve performance, robustness, and maintainability **without changing external behavior or semantics**.

### Tasks
1. Identify performance bottlenecks (e.g. pagination, filtering, indexing).
2. Apply **safe and measurable optimizations**.
3. Document any deeper architectural changes that are identified but not implemented.

### DO NOT (Milestone 3)
- ❌ Do not introduce breaking changes
- ❌ Do not change Parse query semantics
- ❌ Do not refactor architecture unless explicitly requested
- ❌ Do not remove backward compatibility

### Deliverables
- Optional performance improvements
- Clear performance and design notes in documentation

---
