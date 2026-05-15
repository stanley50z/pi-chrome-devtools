# pi-chrome-devtools

Pi extension bridging [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) into pi as native tools. Full browser automation with DevTools-level inspection: network capture, console logs, DOM inspection, performance tracing, screenshots, and more.

## Install

```bash
pi install npm:pi-chrome-devtools
```

Or for local development:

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

Or use environment variables (override settings.json):

| Variable | Type | Default |
|----------|------|---------|
| `PI_CHROME_HEADLESS` | bool | `false` |
| `PI_CHROME_VIEWPORT` | string | `1280x900` |
| `PI_CHROME_AUTO_CONNECT` | bool | `true` |
| `PI_CHROME_BROWSER_URL` | string | — |
| `PI_CHROME_EXECUTABLE` | string | — |
| `PI_CHROME_USER_DATA_DIR` | string | — |
| `PI_CHROME_ISOLATED` | bool | `false` |
| `PI_CHROME_CHANNEL` | string | `stable` |
| `PI_CHROME_EXPERIMENTAL_VISION` | bool | `false` |
| `PI_CHROME_CAT_EMULATION` | bool | `true` |
| `PI_CHROME_CAT_PERFORMANCE` | bool | `true` |
| `PI_CHROME_CAT_NETWORK` | bool | `true` |

### Key Settings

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
