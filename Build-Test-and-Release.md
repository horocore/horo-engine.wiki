# Build, Test, and Release

Horo’s delivery architecture treats build identity, test evidence, artifacts, signing, distribution, and updates as typed, reproducible workflows.

## Development and build

- [Developer Environment](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/delivery/developer-environment.md): supported hosts, tools, setup, daily workflow, and troubleshooting.
- [Build System](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/delivery/build-system.md): CMake target structure, options, dependency pinning, and build rules.
- [Build Cache](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/delivery/build-cache.md): ccache/sccache setup and recovery.

## Testing and quality

- [Testing Architecture](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/delivery/testing-architecture.md): unit, integration, contract, UI, GPU, determinism, and performance coverage.
- [Game Project Testing](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/delivery/game-project-testing.md): downstream project validation.
- [Quality and CI](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/delivery/quality-and-ci.md): CI gates and quality policy.
- [SonarCloud Conventions](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/delivery/sonarcloud-conventions.md): analysis naming and repository conventions.

GPU smoke tests and editor first-frame tests are opt-in. Do not report them as passed unless configured and run on a compatible display and device.

## Release

- [Release Architecture](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/release/release.md): release requests, jobs, targets, artifacts, reproducibility, cancellation, and promotion.
- [Distribution and Update](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/release/distribution-and-update.md): channels, installation, updates, and recovery.
- [Release Security](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/release/release-security.md): signing, trust, credentials, and verification.
- [Release Notes Flow](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/release/release-notes-flow.md): changelog-to-product release note projection.

## Roadmap metadata

Milestones are product checkpoints, not subsystem phases or an implied dependency sequence. Area, roadmap state, roadmap horizon, milestone, parent/sub-issue relationships, and native blockers are independent dimensions. See [Product Roadmap Model](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/delivery/product-roadmap.md).
