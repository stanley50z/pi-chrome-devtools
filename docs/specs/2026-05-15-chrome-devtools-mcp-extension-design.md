# Chrome DevTools MCP Extension for Pi

**Date:** 2026-05-15  
**Status:** Approved  
**Package:** `pi-chrome-devtools`  
**Type:** Pi package (Tier 3 — npm-publishable)

## Overview

A pi extension that bridges Chrome DevTools MCP (`chrome-devtools-mcp`) into pi as native tools. The extension implements an MCP JSON-RPC client over stdio, spawns the MCP server as a child process, discovers all available Chrome DevTools tools, and registers them in pi. The LLM can then control a Chrome browser with full DevTools capabilities: navigation, screenshots, clicking/typing, console logs, network request capture, DOM inspection, performance traces, and emulation.

## Package Structure

```
pi-chrome-devtools/
├── package.json           # Pi package manifest + npm metadata
├── src/
│   ├── index.ts           # Extension entry point — lifecycle, tool registration
│   └── mcp-client.ts      # MCP JSON-RPC client over stdio
├── skills/
│   └── chrome-devtools/
│       └── SKILL.md        # LLM usage instructions
└── docs/
    └── specs/
        └── 2026-05-15-chrome-devtools-mcp-extension-design.md
```

## Architecture

### Data Flow

```
LLM calls mcp_navigate tool
  → pi routes to extension's tool.execute()
    → MCP client formats JSON-RPC "tools/call" request
      → Written to chrome-devtools-mcp child process stdin
        → MCP server receives request, sends CDP command to Chrome
          → Chrome executes, MCP server reads result
            → JSON-RPC response written to stdout
              → Extension reads response, returns ToolResult to pi
                → pi returns result to LLM
```

### Components

#### 1. `package.json` — Pi Package Manifest

Declares the package as a `pi-package` with extension and skill paths, plus npm dependencies.

```json
{
  "name": "pi-chrome-devtools",
  "version": "0.1.0",
  "type": "module",
  "keywords": ["pi-package"],
  "pi": {
    "extensions": ["./src/index.ts"],
    "skills": ["./skills"]
  },
  "dependencies": {
    "chrome-devtools-mcp": "^0.26.0"
  }
}
```

#### 2. `src/mcp-client.ts` — MCP JSON-RPC Client

Implements the MCP client protocol over stdio transport:

- **`spawnMcpServer(config)`** — Spawns `chrome-devtools-mcp` as a child process with CLI flags derived from config. Returns an MCP client handle.
- **`initialize()`** — Sends MCP `initialize` request, receives server capabilities.
- **`listTools()`** — Sends `tools/list`, returns tool definitions (name, description, input schema).
- **`callTool(name, args)`** — Sends `tools/call`, returns tool result.
- **`shutdown()`** — Kills the child process.
- **Process crash recovery** — If the MCP process exits unexpectedly, the next tool call restarts it automatically.

**MCP Protocol (JSON-RPC over stdio):**

Each message is a JSON object terminated by newline. The extension writes to stdin, reads line-delimited JSON from stdout. Request IDs are sequential integers.

```
→ {"jsonrpc":"2.0","id":1,"method":"initialize","params":{...}}
← {"jsonrpc":"2.0","id":1,"result":{...}}
→ {"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}
← {"jsonrpc":"2.0","id":2,"result":{"tools":[...]}}
→ {"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"navigate_page","arguments":{...}}}
← {"jsonrpc":"2.0","id":3,"result":{"content":[...]}}
```

#### 3. `src/index.ts` — Extension Entry Point

Subscribes to lifecycle events and manages tool registration:

- **`session_start`** — Read configuration from pi settings. Do not spawn MCP server yet (lazy init).
- **Tool registration** — After MCP initialization, call `listTools()`, map each MCP tool to a pi tool via `pi.registerTool()`. Tool names are prefixed: `mcp_<original_name>`.
- **`session_shutdown`** — Kill the MCP process, clean up.
- **Tool execution** — Each registered tool's `execute()` calls `mcpClient.callTool(name, params)` and maps the MCP result to pi's `ToolResult` format.

**Configuration (from pi `settings.json`, key `chromeDevtools`):**

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `headless` | boolean | `false` | Run Chrome headless |
| `viewport` | string | `"1280x900"` | Initial viewport size (e.g., `"1280x720"`) |
| `autoConnect` | boolean | `true` | Auto-connect to running Chrome instance (Chrome 144+) |
| `browserUrl` | string | `null` | Connect to existing Chrome at this URL (e.g., `http://127.0.0.1:9222`) |
| `executablePath` | string | `null` | Path to custom Chrome executable |
| `userDataDir` | string | `null` | Custom user data directory for Chrome |
| `isolated` | boolean | `false` | Use temporary user-data-dir, cleaned up on exit |
| `channel` | string | `"stable"` | Chrome channel: `stable`, `canary`, `dev`, `beta` |
| `experimentalVision` | boolean | `false` | Enable coordinate-based click tools (for vision models) |
| `categoryEmulation` | boolean | `true` | Enable emulation tools |
| `categoryPerformance` | boolean | `true` | Enable performance tools |
| `categoryNetwork` | boolean | `true` | Enable network tools |

#### 4. `skills/chrome-devtools/SKILL.md` — LLM Usage Guide

Teaches the LLM how to use the Chrome DevTools tools effectively. Covers:
- Available tool categories and when to use each
- Snapshot/ref pattern for interactive workflows
- Network capture workflow (navigate → wait → list network requests → get request/response body)
- Console capture workflow
- Screenshot workflows
- Common patterns for web development debugging

## Tool Mapping

MCP tool schemas use JSON Schema. The extension converts these to TypeBox schemas for pi's `registerTool()`. Type mapping:

| JSON Schema type | TypeBox |
|---|---|
| `"string"` | `Type.String()` |
| `"number"` | `Type.Number()` |
| `"boolean"` | `Type.Boolean()` |
| `"object"` with properties | `Type.Object({...})` |
| `"array"` | `Type.Array(...)` |
| Optional property | `Type.Optional(...)` |
| Enum strings | `Type.String()` with description listing options |

All parameters are wrapped in `Type.Object({...})` as required by pi's tool system.

## Error Handling

| Scenario | Behavior |
|---|---|
| MCP process not running | Auto-spawn on first tool call |
| MCP process crashed mid-use | Restart, re-initialize, retry tool call once |
| Tool call returns MCP error | Return error content to LLM with descriptive message |
| Invalid arguments | Caught by pi's schema validation before reaching MCP |
| Chrome not reachable | Error returned to LLM with troubleshooting hints |
| Concurrent tool calls | MCP stdio serializes naturally; pi's parallel mode is safe |

## Testing

- **Unit tests** — MCP client message formatting/parsing, tool schema conversion
- **Integration test** — Full flow: spawn MCP server, navigate to a page, take a screenshot, capture network requests
- **Manual test** — Confirm all tool categories work after `pi install`

## Scope Boundaries

**In scope:**
- MCP JSON-RPC stdio client
- Lazy MCP server lifecycle (spawn on first use, kill on shutdown)
- Auto-discovery and registration of all Chrome DevTools MCP tools
- TypeBox schema conversion from JSON Schema
- Configuration via pi settings.json
- LLM usage skill document
- Tier 3 pi package (npm-publishable, `pi install` ready)
- Git repo, push to GitHub

**Out of scope:**
- MCP servers other than chrome-devtools-mcp (though the client is reusable)
- HTTP/SSE transport
- Visual companion / browser-based preview
- OpenClaw browser integration (separate concern)
- Tool allowlist/blocklist filtering (can add later)

## Implementation Notes

- **Binary resolution**: `chrome-devtools-mcp` is a dependency in `package.json`. At runtime, resolve the binary relative to the extension's `__dirname` under `node_modules/.bin/chrome-devtools-mcp`. Fall back to `npx chrome-devtools-mcp` if not found.
- **MCP version**: Lock to `^0.26.0` but the client implements the standard MCP protocol, so minor version bumps should be safe.
- **Process output buffering**: MCP messages are newline-delimited JSON. Use line-by-line reads from stdout. Stderr is logged but not parsed.
