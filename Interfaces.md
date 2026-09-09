# Interfaces

Horo exposes GUI, CLI, and MCP adapters over the same application operations. None of these presentation surfaces owns the underlying business rule.

## CLI

The `horo-engine` executable is the terminal and headless host. Commands validate typed input, invoke application capabilities, and translate structured results at the process boundary.

Read [CLI Architecture](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/interfaces/cli-architecture.md).

## MCP

MCP is a standard capability of both `HoroEditor` and `horo-engine`, not a separate product mode. Its architecture covers:

- transport and session lifecycle;
- a typed tool registry and request lifecycle;
- bounded results and long-running operation ownership;
- cancellation, threading, and structured errors;
- history retention, redaction, permissions, and remote transport policy;
- adapter equivalence with GUI and CLI operations.

Read [MCP Architecture](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/interfaces/mcp-architecture.md).

## Adding an operation

1. Define the authoritative typed capability at the application or owning subsystem boundary.
2. Implement and test the operation without depending on a presentation layer.
3. Add narrow GUI, CLI, or MCP adapters as needed.
4. Preserve structured errors until the boundary can add actionable context.
5. Add parity and regression coverage so adapters cannot drift into separate behavior.

For agent-facing tools, also follow [Editor AI Agent Architecture](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/editor/editor-ai-agent-architecture.md) and [Application Security](https://github.com/abdullahbodur/horo-engine/blob/main/docs/architecture/security/application-security.md).
