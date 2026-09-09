# Extensions and Packages

Horo separates built-in module composition, project gameplay modules, external extensions, and distributable packages. Each boundary has explicit discovery, validation, activation, ownership, and unload behavior.

## Built-in and gameplay modules

A module exposes stable API/model contracts and may contribute runtime behavior, backends, presentation adapters, or declared extension points. Descriptors are inert data; the host composition root validates and activates them.

- [Internal Module Descriptor](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/foundation/internal-module-descriptor.md)
- [Gameplay Module Architecture](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/extensions/gameplay-module.md)
- [Gameplay Module Boundary](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/extensions/gameplay-module-boundary.md)
- [Gameplay Runtime Integration](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/extensions/gameplay-runtime-integration.md)
- [Gameplay Behavior Authoring](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/extensions/gameplay-behavior-authoring.md)
- [Gameplay Module Verification](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/extensions/gameplay-module-verification.md)

## External extensions

Extensions contribute capabilities through versioned, permission-gated contracts. They must not reach into editor internals, native renderer internals, global state, or unversioned C++ implementation details.

- [Extension System Architecture](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/extensions/plugin-system.md)
- [Extension Capability Roadmap](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/extensions/extension-capability-roadmap.md)
- [Current Gameplay Module Contract Audit](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/extensions/gameplay-module-contract-audit.md)

## Packages

Packages are installable content/code units with explicit manifests, trust policy, lifecycle, restore, and release integration.

- [Package System](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/packages/package-system.md)
- [Package Lifecycle](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/packages/package-lifecycle.md)
- [Package Restore](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/packages/package-restore.md)
- [Package Release Integration](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/packages/package-release-integration.md)

Activation and hot reload must revoke capabilities, unregister subscriptions, cancel or drain jobs, and leave no dangling UI, CLI, MCP, data-bus, or observability hooks.
