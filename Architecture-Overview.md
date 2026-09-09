# Architecture Overview

Horo Engine is a layered modular monolith. Separate CMake targets expose narrow typed contracts, while the application hosts compose concrete implementations.

## Product model

The architecture defines two engine hosts:

- `HoroEditor`: the complete graphical host, including the editor workspace and MCP service.
- `horo-engine`: the terminal and headless host, also exposing MCP.

`horopak` is a focused packaging executable, not a third engine host. Runtime network roles are typed plans selected by a host rather than separate executable identities.

## Dependency direction

The intended flow is:

```text
stable API/model contracts
        ↓
authoritative runtime/application behavior
        ↓
adapters and concrete backends
        ↓
host composition roots
```

GUI actions, CLI commands, and MCP tools invoke the same application-level operations. Presentation layers do not own engine business rules.

## Core invariants

- Ownership and lifetime are explicit; RAII, stable handles, generations, and leases are preferred.
- Public contracts remain backend-neutral. Native renderer, platform, and SDK types stay private to concrete targets.
- Module descriptors are inert metadata. Discovery, validation, registration, activation, and deactivation are separate host-owned phases.
- Configuration, commands, results, errors, capabilities, and events use typed models instead of stringly-typed state.
- Cancellation, rollback, partial initialization, device loss, reload, and shutdown are normal lifecycle paths.
- Headless compositions must not acquire accidental GUI or GPU dependencies.
- Hot paths have bounded work and observable performance budgets.

## Normative references

- [System Design](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/foundation/system-design.md)
- [Ownership and Resource Lifetime](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/foundation/ownership-and-resource-lifetime.md)
- [Header Visibility and Ownership](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/foundation/header-visibility-and-ownership.md)
- [Internal Module Descriptor](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/foundation/internal-module-descriptor.md)
- [Current Target and Dependency Inventory](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/foundation/current-target-and-dependency-inventory.md)
- [Desired Project Trees](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/desired-project-tree.md)

The desired tree is a target layout, not proof that every listed path or target exists. Use the current inventory and source tree for implementation status.
