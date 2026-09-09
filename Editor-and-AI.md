# Editor and AI

`HoroEditor` is one graphical host. Project browsing, project creation, onboarding, settings, build workflows, and scene editing are screens, workspaces, panels, or modals inside that host—not separate applications.

## UI ownership

- [GUI Screen Host](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/editor/gui-screen-host.md) owns top-level routes and screen composition.
- [Editor Document Model](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/editor/editor-document-model.md) owns persistent document state and commands.
- [Editor Panel and Tab Architecture](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/editor/editor-panel-host.md) defines persistent workspace surfaces.
- [Editor Modal Host](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/editor/editor-modal-host.md) defines exclusive transient workflows.
- [GUI Design System](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/editor/ui-design-system.md) owns controls, tokens, typography, and interaction states.
- [Localization](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/editor/localization.md) owns user-visible editor copy and locale behavior.

Panels and tabs observe models and issue typed commands; they do not become independent state authorities.

## AI-centric editor model

Horo’s agent design is numeric-first:

- Agents query typed engine and editor state through MCP.
- Transforms, bounds, raycasts, contacts, curves, IDs, and telemetry are preferred over screenshot guessing.
- Visual captures are secondary evidence and should carry entity identifiers and measurements.
- Viewport chat and AI tools mutate state through typed, undoable editor commands.
- Long-running work has explicit cancellation, progress, operation ownership, and bounded history.

Read [Editor AI Agent Architecture](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/editor/editor-ai-agent-architecture.md) together with [MCP Architecture](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/interfaces/mcp-architecture.md) and [Editor Data Bus](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/editor/editor-data-bus.md).

## Additional editor contracts

- [Project Model](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/editor/project-model.md)
- [Editor Hierarchy](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/editor/editor-hierarchy.md)
- [Editor UI Components](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/editor/editor-ui-components.md)
- [Editor Status Bar](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/editor/editor-status-bar.md)

Static HTML files in the editor architecture folder are visual references. The matching Markdown contract remains authoritative.
