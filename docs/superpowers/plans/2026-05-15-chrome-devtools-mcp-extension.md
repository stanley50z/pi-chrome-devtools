# Chrome DevTools MCP Extension — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a pi extension that exposes all Chrome DevTools MCP tools as native pi tools via an MCP JSON-RPC stdio client.

**Architecture:** A thin MCP client (`mcp-client.ts`) handles stdio transport and JSON-RPC protocol. The extension entry point (`index.ts`) uses it to spawn `chrome-devtools-mcp`, discover tools via `tools/list`, convert JSON Schema to TypeBox, and register them in pi. Configuration lives under `chromeDevtools` in pi's `settings.json`.

**Tech Stack:** TypeScript, TypeBox, pi extension API, MCP JSON-RPC over stdio, `chrome-devtools-mcp` npm package, Node.js child_process

---

### Task 1: Initialize Project

**Files:**
- Create: `~/pi-chrome-devtools/package.json`
- Create: `~/pi-chrome-devtools/.gitignore`

- [ ] **Step 1: Write package.json**

```json
{
  "name": "pi-chrome-devtools",
  "version": "0.1.0",
  "description": "Pi extension bridging Chrome DevTools MCP — full browser automation, network/console capture, DOM inspection, and performance tracing.",
  "type": "module",
  "keywords": ["pi-package", "chrome-devtools", "mcp", "browser-automation"],
  "pi": {
    "extensions": ["./src/index.ts"],
    "skills": ["./skills"]
  },
  "dependencies": {
    "chrome-devtools-mcp": "^0.26.0",
    "typebox": "*"
  },
  "peerDependencies": {
    "@earendil-works/pi-coding-agent": "*"
  },
  "bundledDependencies": ["chrome-devtools-mcp"]
}
```

- [ ] **Step 2: Write .gitignore**

```
node_modules/
.env
*.log
.DS_Store
```

- [ ] **Step 3: Create directories**

```bash
mkdir -p ~/pi-chrome-devtools/src ~/pi-chrome-devtools/skills/chrome-devtools
```

- [ ] **Step 4: Install dependencies**

```bash
cd ~/pi-chrome-devtools && npm install
```

- [ ] **Step 5: Verify structure**

```bash
ls ~/pi-chrome-devtools/src ~/pi-chrome-devtools/skills/chrome-devtools
```
Expected: both directories exist, `node_modules/` exists with `chrome-devtools-mcp`.

- [ ] **Step 6: Git init and first commit**

```bash
cd ~/pi-chrome-devtools && git init && git add -A && git commit -m "chore: initialize pi-chrome-devtools package"
```

---

### Task 2: MCP Client — Spawn + Initialize

**Files:**
- Create: `~/pi-chrome-devtools/src/mcp-client.ts`

- [ ] **Step 1: Write MCP client module**

This module exports a `McpClient` class that manages the child process and JSON-RPC communication.

```typescript
// src/mcp-client.ts
import { spawn, type ChildProcess } from "node:child_process";
import { join, dirname } from "node:path";
import { fileURLToPath } from "node:url";

// ── Types ──────────────────────────────────────────────────────

export interface McpToolDefinition {
  name: string;
  description?: string;
  inputSchema: {
    type: "object";
    properties?: Record<string, JsonSchemaProperty>;
    required?: string[];
  };
}

export interface JsonSchemaProperty {
  type?: string;
  description?: string;
  enum?: string[];
  items?: JsonSchemaProperty;
  properties?: Record<string, JsonSchemaProperty>;
  required?: string[];
}

export interface McpToolResult {
  content: Array<{ type: "text"; text: string } | { type: "image"; data: string; mimeType: string }>;
  isError?: boolean;
}

export interface McpConfig {
  headless?: boolean;
  viewport?: string;
  autoConnect?: boolean;
  browserUrl?: string;
  executablePath?: string;
  userDataDir?: string;
  isolated?: boolean;
  channel?: string;
  experimentalVision?: boolean;
  categoryEmulation?: boolean;
  categoryPerformance?: boolean;
  categoryNetwork?: boolean;
}

// ── Client ─────────────────────────────────────────────────────

export class McpClient {
  private process: ChildProcess | null = null;
  private nextId = 1;
  private pending = new Map<number, { resolve: (value: unknown) => void; reject: (err: Error) => void }>();
  private buffer = "";
  private crashed = false;
  private config: McpConfig;
  private serverCapabilities: Record<string, unknown> = {};

  constructor(config: McpConfig = {}) {
    this.config = config;
  }

  // ── CLI argument building ────────────────────────────────────

  private buildArgs(): string[] {
    const args: string[] = [];
    const c = this.config;

    if (c.headless) args.push("--headless");
    if (c.viewport) args.push("--viewport", c.viewport);
    if (c.autoConnect !== false) args.push("--auto-connect");
    if (c.browserUrl) args.push("--browserUrl", c.browserUrl);
    if (c.executablePath) args.push("--executablePath", c.executablePath);
    if (c.userDataDir) args.push("--userDataDir", c.userDataDir);
    if (c.isolated) args.push("--isolated");
    if (c.channel) args.push("--channel", c.channel);
    if (c.experimentalVision) args.push("--experimentalVision");
    if (c.categoryEmulation === false) args.push("--categoryEmulation", "false");
    if (c.categoryPerformance === false) args.push("--categoryPerformance", "false");
    if (c.categoryNetwork === false) args.push("--categoryNetwork", "false");

    return args;
  }

  private resolveBinary(): string {
    // Try node_modules/.bin relative to this file first
    const __dirname = dirname(fileURLToPath(import.meta.url));
    const localBin = join(__dirname, "..", "node_modules", ".bin", "chrome-devtools-mcp");
    return localBin;
  }

  // ── Process lifecycle ────────────────────────────────────────

  start(): Promise<void> {
    return new Promise((resolve, reject) => {
      const binary = this.resolveBinary();
      const args = this.buildArgs();
      this.process = spawn(binary, args, {
        stdio: ["pipe", "pipe", "pipe"],
      });

      // Attach stdout handler FIRST (before sending anything) to avoid race
      this.process.stdout!.on("data", (data: Buffer) => {
        this.buffer += data.toString();
        const lines = this.buffer.split("\n");
        this.buffer = lines.pop() || "";
        for (const line of lines) {
          if (line.trim()) this.handleLine(line);
        }
      });

      this.process.stderr!.on("data", (data: Buffer) => {
        const msg = data.toString().trim();
        if (msg) console.error("[chrome-devtools-mcp]", msg);
      });

      this.process.on("error", (err) => {
        this.crashed = true;
        reject(err);
      });

      this.process.on("exit", (code) => {
        this.crashed = true;
        this.process = null;
        for (const [, p] of this.pending) {
          p.reject(new Error(`MCP process exited with code ${code}`));
        }
        this.pending.clear();
      });

      // Send initialize AFTER stdout handler is attached
      this.sendRequest("initialize", {
        protocolVersion: "2024-11-05",
        capabilities: {},
        clientInfo: { name: "pi-chrome-devtools", version: "0.1.0" },
      })
        .then((result: any) => {
          this.serverCapabilities = result.capabilities || {};
          this.sendNotification("notifications/initialized", {});
          resolve();
        })
        .catch(reject);
    });
  }

  isRunning(): boolean {
    return this.process !== null && !this.crashed;
  }

  async ensureRunning(): Promise<void> {
    if (!this.isRunning()) {
      this.crashed = false;
      this.nextId = 1;
      await this.start();
    }
  }

  shutdown(): void {
    if (this.process) {
      // Reject all pending
      for (const [, p] of this.pending) {
        p.reject(new Error("MCP client shutting down"));
      }
      this.pending.clear();
      this.process.kill("SIGTERM");
      this.process = null;
      this.crashed = true;
    }
  }

  // ── JSON-RPC protocol ────────────────────────────────────────

  private handleLine(line: string): void {
    try {
      const msg = JSON.parse(line);
      if (msg.id !== undefined && this.pending.has(msg.id)) {
        const { resolve, reject } = this.pending.get(msg.id)!;
        this.pending.delete(msg.id);
        if (msg.error) {
          reject(new Error(`MCP error ${msg.error.code}: ${msg.error.message}`));
        } else {
          resolve(msg.result);
        }
      }
    } catch {
      // ignore non-JSON lines
    }
  }

  private sendRequest(method: string, params?: Record<string, unknown>): Promise<unknown> {
    const id = this.nextId++;
    const request = JSON.stringify({ jsonrpc: "2.0", id, method, params: params || {} });
    this.process!.stdin!.write(request + "\n");

    return new Promise((resolve, reject) => {
      this.pending.set(id, { resolve, reject });

      // Timeout after 60s
      setTimeout(() => {
        if (this.pending.has(id)) {
          this.pending.delete(id);
          reject(new Error(`MCP request '${method}' timed out`));
        }
      }, 60_000);
    });
  }

  private sendNotification(method: string, params?: Record<string, unknown>): void {
    const notification = JSON.stringify({ jsonrpc: "2.0", method, params: params || {} });
    this.process!.stdin!.write(notification + "\n");
  }

  // ── MCP methods ──────────────────────────────────────────────

  async listTools(): Promise<McpToolDefinition[]> {
    const result = (await this.sendRequest("tools/list", {})) as { tools: McpToolDefinition[] };
    return result.tools;
  }

  async callTool(name: string, args: Record<string, unknown>): Promise<McpToolResult> {
    const result = (await this.sendRequest("tools/call", {
      name,
      arguments: args,
    })) as McpToolResult;
    return result;
  }
}
```

- [ ] **Step 2: Commit**

```bash
cd ~/pi-chrome-devtools && git add src/mcp-client.ts && git commit -m "feat: add MCP JSON-RPC stdio client"
```

---

### Task 3: JSON Schema → TypeBox Conversion

**Files:**
- Create: `~/pi-chrome-devtools/src/schema-convert.ts`

- [ ] **Step 1: Write schema converter**

```typescript
// src/schema-convert.ts
import { Type, type TObject, type TSchema } from "typebox";
import type { JsonSchemaProperty } from "./mcp-client.js";

/**
 * Convert a JSON Schema object (with optional "properties" and "required" arrays)
 * into a TypeBox TObject. Returns a plain TObject for parameterless tools.
 */
export function jsonSchemaToTypeBox(
  schema: { properties?: Record<string, JsonSchemaProperty>; required?: string[] } | undefined,
): TObject {
  if (!schema || !schema.properties || Object.keys(schema.properties).length === 0) {
    return Type.Object({});
  }

  const required = new Set(schema.required || []);
  const props: Record<string, TSchema> = {};

  for (const [key, prop] of Object.entries(schema.properties)) {
    const converted = convertProperty(prop);
    props[key] = required.has(key) ? converted : Type.Optional(converted);
  }

  return Type.Object(props);
}

function convertProperty(prop: JsonSchemaProperty): TSchema {
  const type = prop.type || "string";

  switch (type) {
    case "string":
      if (prop.enum && prop.enum.length > 0) {
        return Type.String({ description: prop.description });
      }
      return Type.String(prop.description ? { description: prop.description } : {});

    case "number":
      return Type.Number(prop.description ? { description: prop.description } : {});

    case "boolean":
      return Type.Boolean(prop.description ? { description: prop.description } : {});

    case "array":
      if (prop.items) {
        const itemSchema = convertProperty(prop.items);
        return Type.Array(itemSchema, prop.description ? { description: prop.description } : {});
      }
      return Type.Array(Type.Unknown(), prop.description ? { description: prop.description } : {});

    case "object":
      if (prop.properties) {
        const nestedRequired = new Set(prop.required || []);
        const props: Record<string, TSchema> = {};
        for (const [key, value] of Object.entries(prop.properties)) {
          const converted = convertProperty(value);
          props[key] = nestedRequired.has(key) ? converted : Type.Optional(converted);
        }
        return Type.Object(props, prop.description ? { description: prop.description } : {});
      }
      return Type.Object({}, prop.description ? { description: prop.description } : {});

    default:
      return Type.String({ description: prop.description || `Type: ${type}` });
  }
}
```

- [ ] **Step 2: Commit**

```bash
cd ~/pi-chrome-devtools && git add src/schema-convert.ts && git commit -m "feat: add JSON Schema to TypeBox converter"
```

---

### Task 4: Extension Entry Point

**Files:**
- Create: `~/pi-chrome-devtools/src/index.ts`

- [ ] **Step 1: Write extension entry point**

```typescript
// src/index.ts
import type { ExtensionAPI } from "@earendil-works/pi-coding-agent";
import type { TObject } from "typebox";
import { McpClient, type McpConfig, type McpToolDefinition } from "./mcp-client.js";
import { jsonSchemaToTypeBox } from "./schema-convert.js";

// ── Configuration ──────────────────────────────────────────────

import { readFileSync } from "node:fs";
import { join } from "node:path";
import { homedir } from "node:os";

function readConfig(): McpConfig {
  // Read from pi's settings.json (global + project). Env vars override.
  const cfg: Record<string, unknown> = {};
  const sources = [
    join(homedir(), ".pi", "agent", "settings.json"),  // global
    join(process.cwd(), ".pi", "settings.json"),         // project (overrides)
  ];
  for (const path of sources) {
    try {
      const raw = readFileSync(path, "utf-8");
      const parsed = JSON.parse(raw);
      if (parsed.chromeDevtools) Object.assign(cfg, parsed.chromeDevtools);
    } catch { /* file missing or invalid — skip */ }
  }

  return {
    headless: envBool("PI_CHROME_HEADLESS") ?? (cfg.headless as boolean) ?? false,
    viewport: envStr("PI_CHROME_VIEWPORT") ?? (cfg.viewport as string) ?? "1280x900",
    autoConnect: envBool("PI_CHROME_AUTO_CONNECT") ?? (cfg.autoConnect as boolean) ?? true,
    browserUrl: envStr("PI_CHROME_BROWSER_URL") ?? (cfg.browserUrl as string) ?? undefined,
    executablePath: envStr("PI_CHROME_EXECUTABLE") ?? (cfg.executablePath as string) ?? undefined,
    userDataDir: envStr("PI_CHROME_USER_DATA_DIR") ?? (cfg.userDataDir as string) ?? undefined,
    isolated: envBool("PI_CHROME_ISOLATED") ?? (cfg.isolated as boolean) ?? false,
    channel: envStr("PI_CHROME_CHANNEL") ?? (cfg.channel as string) ?? "stable",
    experimentalVision: envBool("PI_CHROME_EXPERIMENTAL_VISION") ?? (cfg.experimentalVision as boolean) ?? false,
    categoryEmulation: envBool("PI_CHROME_CAT_EMULATION") ?? (cfg.categoryEmulation as boolean) ?? true,
    categoryPerformance: envBool("PI_CHROME_CAT_PERFORMANCE") ?? (cfg.categoryPerformance as boolean) ?? true,
    categoryNetwork: envBool("PI_CHROME_CAT_NETWORK") ?? (cfg.categoryNetwork as boolean) ?? true,
  };
}

function envBool(key: string): boolean | undefined {
  const val = process.env[key];
  if (val === undefined) return undefined;
  return val !== "0" && val !== "false" && val !== "";
}

function envStr(key: string): string | undefined {
  return process.env[key] || undefined;
}

// ── Extension ──────────────────────────────────────────────────

export default function (pi: ExtensionAPI) {
  let client: McpClient | null = null;
  let registeredTools: string[] = [];

  // ── Tool registration ────────────────────────────────────────

  async function registerTools(ctx: ExtensionContext): Promise<void> {
    if (!client) return;

    const tools = await client.listTools();
    const seen = new Set<string>();

    for (const mcpTool of tools) {
      const piName = "mcp_" + mcpTool.name;
      seen.add(piName);

      // Skip if already registered
      if (registeredTools.includes(piName)) continue;

      const params: TObject = jsonSchemaToTypeBox(mcpTool.inputSchema);

      pi.registerTool({
        name: piName,
        label: `MCP: ${mcpTool.name}`,
        description: mcpTool.description || `Chrome DevTools: ${mcpTool.name}`,
        parameters: params,
        async execute(_toolCallId, argsObj) {
          if (!client) throw new Error("MCP client not initialized");
          await client.ensureRunning();

          const result = await client.callTool(mcpTool.name, argsObj as Record<string, unknown>);

          if (result.isError) {
            const errorText = result.content.map((c) => (c.type === "text" ? c.text : "[image]")).join("\n");
            return {
              content: [{ type: "text", text: `MCP tool error: ${errorText}` }],
              details: { isError: true },
            };
          }

          return {
            content: result.content.map((c) => {
              if (c.type === "image") {
                return {
                  type: "image",
                  source: { type: "base64", mediaType: c.mimeType, data: c.data },
                };
              }
              return { type: "text", text: c.text };
            }),
            details: {},
          };
        },
      });

      registeredTools.push(piName);
    }
  }

  // ── Lifecycle ────────────────────────────────────────────────

  pi.on("session_start", async (_event, ctx) => {
    const config = readConfig();

    // Create client but don't start MCP server yet (lazy init)
    client = new McpClient(config);

    // Pre-connect in background if auto-managed mode
    if (config.autoConnect && !config.browserUrl) {
      try {
        await client.ensureRunning();
        await registerTools(ctx);
        ctx.ui?.notify?.("Chrome DevTools MCP ready", "info");
      } catch (err: any) {
        ctx.ui?.notify?.(`Chrome DevTools MCP startup failed: ${err.message}`, "error");
      }
    }
  });

  pi.on("session_shutdown", () => {
    if (client) {
      client.shutdown();
      client = null;
    }
    registeredTools = [];
  });

  // Register a command to manually connect/reconnect
  pi.registerCommand("chrome-devtools-connect", {
    description: "Connect to Chrome DevTools MCP and register tools",
    handler: async (_args, ctx) => {
      if (!client) {
        client = new McpClient(readConfig());
      }
      try {
        await client.ensureRunning();
        await registerTools(ctx);
        ctx.ui.notify("Chrome DevTools MCP connected — tools registered", "success");
      } catch (err: any) {
        ctx.ui.notify(`Connection failed: ${err.message}`, "error");
      }
    },
  });

  pi.registerCommand("chrome-devtools-disconnect", {
    description: "Disconnect from Chrome DevTools MCP",
    handler: async (_args, ctx) => {
      if (client) {
        client.shutdown();
        client = null;
        registeredTools = [];
        ctx.ui.notify("Chrome DevTools MCP disconnected", "info");
      }
    },
  });
}
```

- [ ] **Step 2: Commit**

```bash
cd ~/pi-chrome-devtools && git add src/index.ts && git commit -m "feat: add extension entry point with lifecycle and tool registration"
```

---

### Task 5: LLM Usage Skill

**Files:**
- Create: `~/pi-chrome-devtools/skills/chrome-devtools/SKILL.md`

- [ ] **Step 1: Write SKILL.md**

```markdown
---
name: chrome-devtools-mcp
description: "Full Chrome DevTools browser automation via MCP. Use when the user asks to browse the web, capture network requests, inspect console logs, take screenshots, fill forms, click elements, run performance traces, or debug web applications."
---

# Chrome DevTools MCP

Full-featured browser automation and DevTools inspection via the Chrome DevTools MCP protocol. All tools are prefixed with `mcp_`.

## Setup

The extension must be connected before tools are available:

```
/chrome-devtools-connect
```

To disconnect:

```
/chrome-devtools-disconnect
```

## Tool Categories

### Navigation
- `mcp_navigate_page` — Navigate to a URL
- `mcp_navigate_page_history` — Go back/forward
- `mcp_new_page` / `mcp_select_page` / `mcp_close_page` / `mcp_list_pages` — Tab management

### Interaction
- `mcp_click` — Click an element by selector or coordinates
- `mcp_type` — Type into an input field
- `mcp_press_key` — Press a specific keyboard key
- `mcp_wait_for` — Wait for text or element to appear
- `mcp_evaluate_script` — Execute JavaScript in the page
- `mcp_drag` / `mcp_hover` — Drag and hover interactions
- `mcp_handle_dialog` — Accept or dismiss browser dialogs

### Screenshots & Visual
- `mcp_take_screenshot` — Capture a screenshot of the current page (returns image)
- `mcp_take_snapshot` — Get an accessibility snapshot of the page (text-based DOM tree)

### Network
- `mcp_list_network_requests` — List all captured network requests since page load
- `mcp_get_network_request` — Get full request/response details for a specific request

### Console
- `mcp_list_console_messages` — List all captured console messages
- `mcp_get_console_message` — Get full details for a specific console message

### DOM & Elements
- `mcp_get_element_properties` — Get computed properties of a DOM element
- `mcp_get_dom_tree` — Get the DOM tree of the page or a specific node

### Emulation
- `mcp_emulate` — Emulate device, geolocation, or other features
- `mcp_resize_page` — Resize the browser viewport

### Performance
- `mcp_performance_start_trace` / `mcp_performance_stop_trace` — Record and analyze performance traces

## Critical Rules

1. **Take snapshots after state changes** — After navigating, clicking, or typing, use `mcp_take_snapshot` to get current page state. Refs/selectors can change.
2. **Network capture workflow** — Navigate first, then use `mcp_list_network_requests` to see all requests. Use `mcp_get_network_request` for details on specific requests.
3. **Console capture workflow** — Use `mcp_list_console_messages` after page interactions to see what the page logged.
4. **Screenshots are images** — `mcp_take_screenshot` returns image data directly, not a file path. The user can see it.
5. **Close pages when done** — Use `mcp_close_page` to clean up tabs you created.
6. **One interaction + snapshot per cycle** — Don't batch multiple interactions without checking state between them.

## Common Patterns

### Inspecting backend API calls
```
mcp_navigate_page → url="https://example.com"
mcp_list_network_requests → see all XHR/fetch requests
mcp_get_network_request → reqid=<id> → see request/response body
```

### Debugging console errors
```
mcp_navigate_page → url="https://example.com"
mcp_list_console_messages → see errors, warnings, logs
```

### Filling a form
```
mcp_navigate_page → url="https://example.com/form"
mcp_take_snapshot → get element refs
mcp_type → ref=<ref>, text="value"
mcp_click → ref=<submit-button-ref>
mcp_take_snapshot → verify result
```
```

- [ ] **Step 2: Commit**

```bash
cd ~/pi-chrome-devtools && git add skills/ && git commit -m "docs: add Chrome DevTools LLM usage skill"
```

---

### Task 6: GitHub Repo Setup + Push

**Files:**
- Create: `~/pi-chrome-devtools/README.md`

- [ ] **Step 1: Write README.md**

```markdown
# pi-chrome-devtools

Pi extension bridging [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) into pi as native tools. Full browser automation with DevTools-level inspection: network capture, console logs, DOM inspection, performance tracing, screenshots, and more.

## Install

```bash
pi install npm:pi-chrome-devtools
```

Or for development:

```bash
pi install ./pi-chrome-devtools
```

## Usage

1. Connect to Chrome DevTools MCP (starts Chrome and registers tools):

```
/chrome-devtools-connect
```

2. All tools are available with the `mcp_` prefix. For example:

```
mcp_navigate_page → url="https://example.com"
mcp_take_screenshot
mcp_list_network_requests
mcp_get_network_request → reqid=<id>
```

3. Disconnect when done:

```
/chrome-devtools-disconnect
```

## Configuration

Add to pi's `settings.json` under the `chromeDevtools` key:

```json
{
  "chromeDevtools": {
    "headless": false,
    "viewport": "1280x900",
    "autoConnect": true,
    "channel": "stable",
    "categoryNetwork": true,
    "categoryPerformance": true,
    "categoryEmulation": true
  }
}
```

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `headless` | boolean | `false` | Run Chrome without UI |
| `viewport` | string | `"1280x900"` | Initial viewport size |
| `autoConnect` | boolean | `true` | Auto-connect on session start |
| `browserUrl` | string | — | Connect to existing Chrome (e.g. `http://127.0.0.1:9222`) |
| `executablePath` | string | — | Path to custom Chrome binary |
| `userDataDir` | string | — | Custom user data directory |
| `isolated` | boolean | `false` | Use temporary profile |
| `channel` | string | `"stable"` | Chrome channel: stable, canary, dev, beta |
| `experimentalVision` | boolean | `false` | Enable coordinate-based click tools |
| `categoryEmulation` | boolean | `true` | Enable emulation tools |
| `categoryPerformance` | boolean | `true` | Enable performance tools |
| `categoryNetwork` | boolean | `true` | Enable network tools |

## How It Works

The extension implements an MCP JSON-RPC client over stdio. On connect, it spawns `chrome-devtools-mcp` as a child process, sends `tools/list` to discover all available tools, converts their JSON Schema definitions to TypeBox, and registers each as a native pi tool. Tool calls are forwarded to the MCP server and results flow back to the LLM.

## License

MIT
```

- [ ] **Step 2: Create GitHub repo and push**

```bash
cd ~/pi-chrome-devtools

# Create repo on GitHub
gh repo create pi-chrome-devtools --public --description "Pi extension bridging Chrome DevTools MCP — full browser automation, network/console capture, DOM inspection, and performance tracing." --source=. --remote=origin --push
```

- [ ] **Step 3: Verify repo exists**

```bash
gh repo view stanley50z/pi-chrome-devtools --json name,url
```
Expected: shows repo name and URL.

- [ ] **Step 4: Commit README**

```bash
cd ~/pi-chrome-devtools && git add README.md && git commit -m "docs: add README" && git push
```

---

### Task 7: Local Installation + Smoke Test

**Files:** none (verification only)

- [ ] **Step 1: Install the package locally**

```bash
pi install ~/pi-chrome-devtools
```

- [ ] **Step 2: Verify package appears in pi list**

```bash
pi list
```
Expected: `pi-chrome-devtools` appears in the list.

- [ ] **Step 3: Start pi and test connect command**

Launch pi and run:

```
/chrome-devtools-connect
```

Expected: notification "Chrome DevTools MCP connected — tools registered"

- [ ] **Step 4: Verify tools are available**

Ask the LLM: "What Chrome DevTools tools are available?"

Expected: LLM lists tools with `mcp_` prefix. 

- [ ] **Step 5: Basic smoke test — navigate + screenshot**

Ask the LLM: "Navigate to example.com and take a screenshot"

Expected: Chrome opens, navigates, screenshot is captured and displayed.

- [ ] **Step 6: Network capture test**

Ask the LLM: "Navigate to example.com and show me all network requests"

Expected: List of network requests displayed.

- [ ] **Step 7: Disconnect test**

```
/chrome-devtools-disconnect
```

Expected: Chrome closes, notification "Chrome DevTools MCP disconnected".
```

- [ ] **Step 8: Final commit if any fixes needed**

```bash
cd ~/pi-chrome-devtools && git add -A && git commit -m "chore: finalize" && git push
```
