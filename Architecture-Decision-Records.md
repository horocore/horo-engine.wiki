# Architecture Decision Records

Architecture Decision Records (ADRs) capture significant choices: context, decision, consequences, and rejected alternatives.

[Browse the maintained ADR index](https://github.com/abdullahbodur/horo-engine/blob/main/docs/adr/README.md)

## Status meanings

| Status | Meaning |
|---|---|
| Proposed | Under review; not yet accepted architecture policy |
| Accepted | Approved and normative within its stated scope |
| Deprecated | Retained for history but no longer recommended |
| Superseded | Replaced by a later ADR, which should be followed instead |

## How to use an ADR

1. Check its status and scope before applying it.
2. Follow `Supersedes`, `Superseded by`, companion decision, and normative-document links.
3. Read the owning architecture document for the complete subsystem contract.
4. Check the current implementation and tests; an accepted target decision may still be under migration.

Accepted ADRs are immutable. A later decision may supersede one, but historical records remain available and linked from the index.

## Major decision families

The catalog includes decisions for CI and artifact identity; configuration and errors; gameplay modules; rendering and GPU diagnostics; extensions and packages; animation, audio, runtime UI, physics, character control, prefabs, networking, navigation and AI, persistence, cinematics, VFX, platform services, terrain, destruction, procedural generation, XR, virtual texturing, Android, and renderer synchronization/resource state.

Always link readers to the repository ADR rather than copying a decision into the wiki. This prevents the summary from becoming a second source of truth.
