# Contributing

Horo Engine is an active-development C++20 codebase. Contributions should protect correctness, ownership and lifetime safety, architecture consistency, and regression coverage.

## Before changing code

1. Read [AGENTS.md](https://github.com/abdullahbodur/horo-engine/blob/main/AGENTS.md), which is the repository working contract.
2. Read the [Architecture Index](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/README.md), [System Design](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/foundation/system-design.md), and the owning subsystem document.
3. Search the [ADR index](https://github.com/abdullahbodur/horo-engine/blob/main/docs/adr/README.md) for relevant accepted decisions.
4. Trace declarations, definitions, callers, tests, target ownership, and lifecycle boundaries before changing a contract.
5. Check current implementation status instead of assuming desired-tree paths exist.

## Engineering expectations

- Prefer narrow typed APIs, explicit ownership, RAII, and value semantics.
- Keep native backend types private and dependency direction forward.
- Keep composition in hosts and application boundaries.
- Preserve errors until a boundary can add context.
- Design cancellation, rollback, partial initialization, and shutdown with the happy path.
- Add regression coverage for behavior changes when practical.
- Avoid unrelated cleanup and preserve existing worktree changes.

## Documentation changes

Repository architecture documents and ADRs are authoritative. Update those sources first. Wiki pages should remain concise guides that link to the canonical documents.

Public C++ declarations own full Doxygen contracts. Out-of-line definitions should use `@copydoc` rather than duplicating parameter and return documentation.

## Validation

Run targeted tests first, followed by broader validation appropriate to the changed boundary. The canonical local skeleton is:

```bash
cmake -S . -B build/skeleton -DBUILD_TESTING=ON
cmake --build build/skeleton --parallel
ctest --test-dir build/skeleton --output-on-failure
```

See [Testing Architecture](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/delivery/testing-architecture.md) for the complete matrix.
