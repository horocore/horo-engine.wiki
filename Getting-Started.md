# Getting Started

Horo Engine currently targets engine contributors and architecture reviewers. It is not yet a stable end-user SDK or ready-to-use editor release.

## Prerequisites

The supported host and tool requirements are maintained in the [Developer Environment](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/delivery/developer-environment.md) document. Install the repository-owned Python dependencies before configuring a test build:

```bash
python3 -m pip install -r scripts/requirements.txt
```

## Configure and build

From the repository root:

```bash
cmake -S . -B build/skeleton -DBUILD_TESTING=ON
cmake --build build/skeleton --parallel
```

`HORO_BUILD_PHYSICS_NATIVE` defaults to `ON`. GPU smoke tests are opt-in because they require a compatible display and graphics device.

## Run tests

Run the normal non-GPU suite:

```bash
ctest --test-dir build/skeleton -LE gpu --output-on-failure
```

Run Python tooling tests:

```bash
python3 -m pytest tests/python
```

For test layers, tags, fixtures, deterministic testing, and GPU requirements, see [Testing Architecture](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/delivery/testing-architecture.md).

## Recommended reading

1. [System Design](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/foundation/system-design.md)
2. [Architecture Glossary](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/foundation/glossary.md)
3. [Error and Diagnostics](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/foundation/error-and-diagnostics.md)
4. [Runtime Lifecycle](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/runtime/runtime-lifecycle.md)
5. The architecture page for the subsystem you plan to change

Before editing, read the repository [agent and contributor contract](https://github.com/abdullahbodur/horo-engine/blob/main/AGENTS.md) and inspect the real implementation. The worktree may contain changes that must be preserved.
