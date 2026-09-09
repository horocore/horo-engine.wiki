# Architecture Map

Use this page to find the owning normative document for a change. The full, maintained catalog is the repository [Architecture Index](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/README.md).

| Area | What it owns | Entry point |
|---|---|---|
| Foundation | Dependency direction, contracts, ownership, errors, configuration, jobs, math, platform abstraction | [Foundation docs](https://github.com/abdullahbodur/horo-engine/tree/main/docs/architecture/foundation) |
| Runtime | Lifecycle, scenes, rendering, assets, input, physics, audio, networking, UI, AI, streaming, and gameplay systems | [Runtime docs](https://github.com/abdullahbodur/horo-engine/tree/main/docs/architecture/runtime) |
| Editor | GUI composition, documents, panels, modals, localization, project state, and AI workflows | [Editor docs](https://github.com/abdullahbodur/horo-engine/tree/main/docs/architecture/editor) |
| Extensions | Gameplay modules, extension contributions, verification, and plugin boundaries | [Extension docs](https://github.com/abdullahbodur/horo-engine/tree/main/docs/architecture/extensions) |
| Packages | Package lifecycle, restore, and release integration | [Package docs](https://github.com/abdullahbodur/horo-engine/tree/main/docs/architecture/packages) |
| Interfaces | CLI and MCP adapters over application operations | [Interface docs](https://github.com/abdullahbodur/horo-engine/tree/main/docs/architecture/interfaces) |
| Security | Running-application trust and capability policy | [Application Security](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/security/application-security.md) |
| Observability | Logs, metrics, profiling, diagnostic capture, and developer instrumentation | [Observability docs](https://github.com/abdullahbodur/horo-engine/tree/main/docs/architecture/observability) |
| Delivery | Developer setup, CMake, test architecture, CI, quality, cache, and roadmap taxonomy | [Delivery docs](https://github.com/abdullahbodur/horo-engine/tree/main/docs/architecture/delivery) |
| Release | Artifacts, signing, distribution, updates, and release notes | [Release docs](https://github.com/abdullahbodur/horo-engine/tree/main/docs/architecture/release) |
| ADRs | Significant architectural decisions, status, consequences, and rejected alternatives | [ADR index](https://github.com/abdullahbodur/horo-engine/blob/main/docs/adr/README.md) |

## How documents relate

- Architecture documents are normative subsystem contracts.
- Accepted ADRs record decisions that shape or constrain those contracts.
- Proposed ADRs are not accepted policy until their status changes.
- The current target inventory is an evidence snapshot, not permission to preserve known divergences.
- HTML files under architecture folders are UI reference designs, not independent sources of architecture truth.
