# Runtime Systems

Runtime code owns authoritative engine state and execution. It publishes backend-neutral snapshots and typed operations to hosts and presentation adapters.

## Core runtime

- [Runtime Lifecycle](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/runtime/runtime-lifecycle.md): startup, frame phases, fixed-step simulation, play state, suspension, and shutdown.
- [Scene Runtime](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/runtime/scene-runtime.md): scene definitions, ECS ownership, structural changes, references, and transitions.
- [Asset Pipeline](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/runtime/asset-pipeline.md): import, metadata, cook, cache, and publication boundaries.
- [Input Architecture](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/runtime/input-architecture.md): snapshots, action maps, focus, capture, and simulation input frames.

## Rendering

- [Rendering Architecture](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/runtime/rendering-architecture.md)
- [Render Backend Parity Contract](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/runtime/render-backend-parity-contract.md)
- [Renderer Distribution and Availability](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/runtime/renderer-distribution-and-availability.md)
- [Material and Shader Model](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/runtime/material-and-shader-model.md)
- [Advanced Rendering](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/runtime/advanced-rendering-architecture.md)
- [Virtual Texturing](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/runtime/virtual-texturing-architecture.md)

OpenGL, Metal, Vulkan, D3D12, Null, and future interactive backends are concrete peers behind Horo-owned contracts. Backend selection occurs in a composition root before window and presentation creation.

## Simulation and world systems

- [Physics](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/runtime/physics-architecture.md)
- [Character Controller](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/runtime/character-controller-architecture.md)
- [Animation](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/runtime/animation-architecture.md)
- [Navigation and AI](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/runtime/navigation-and-ai-architecture.md)
- [World Streaming](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/runtime/world-streaming-architecture.md)
- [Coordinate Precision and Origin Rebasing](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/runtime/coordinate-precision-and-origin-rebasing.md)
- [Terrain and Foliage](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/runtime/terrain-and-foliage-architecture.md)
- [Procedural Generation](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/runtime/procedural-generation-architecture.md)
- [Destruction and Fracture](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/runtime/destruction-and-fracture-architecture.md)

## Presentation, media, and online systems

- [Game UI and HUD](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/runtime/game-ui-and-hud.md)
- [Accessibility](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/runtime/accessibility-architecture.md)
- [Audio](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/runtime/audio-architecture.md)
- [VFX and Particles](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/runtime/vfx-and-particles-architecture.md)
- [Cinematic Sequencer](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/runtime/cinematic-sequencer-architecture.md)
- [Networking](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/runtime/networking-architecture.md)
- [Multiplayer Replication](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/runtime/multiplayer-replication-architecture.md)
- [Save Game and Persistence](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/runtime/save-game-and-persistence.md)
- [Platform Services](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/runtime/platform-services-architecture.md)
- [XR](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/runtime/vr-ar-architecture.md)

Many advanced systems are architecture targets in active development. Consult the [current implementation inventory](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/foundation/current-target-and-dependency-inventory.md) before relying on availability.
