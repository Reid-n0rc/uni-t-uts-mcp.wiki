# Getting Started

## Requirements

- **Node.js 22 or newer** (CI tests Node 22 and 24).
- A **UNI-T UTS series analyzer on your network**, reachable from the machine that runs the server. Raw SCPI is served on **TCP port 5025** (verified on the UTS3036B; some other models are expected to behave the same but are untested).
- An MCP client such as Claude Code or Claude Desktop.

The server is pure Node (no native modules, no VISA). It is developed on macOS; Linux and Windows support is being validated in CI (see [issue #62](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/62)).

## Prepare the analyzer

1. Connect the analyzer to your network and note its IP address (shown in the instrument's LAN/system settings).
2. Check that port 5025 is reachable from your computer:
   - macOS / Linux: `nc -z -w 2 192.168.1.100 5025`
   - Windows (PowerShell): `Test-NetConnection 192.168.1.100 -Port 5025`
3. Replace `192.168.1.100` in this page with your analyzer's address. Never commit real addresses or serial numbers to a repository.

## Install from source

Nothing is published to npm or as a Docker image yet, so build it locally:

```sh
git clone https://github.com/Reid-n0rc/uni-t-uts-mcp.git
cd uni-t-uts-mcp
npm ci
npm run build
```

`npm run build` produces `build/index.js`, the server's entry point.

## Configure your MCP client

The server speaks MCP over stdio. Give it the analyzer's address in the `UTS_IP` environment variable and it connects automatically at startup (a failed auto-connect is only logged; you can still call the `connect` tool).

### Claude Code

```sh
claude mcp add uni-t-uts -e UTS_IP=192.168.1.100 -- node /absolute/path/to/uni-t-uts-mcp/build/index.js
```

### Claude Desktop (or any client that uses a JSON config)

macOS / Linux:

```json
{
  "mcpServers": {
    "uni-t-uts": {
      "command": "node",
      "args": ["/absolute/path/to/uni-t-uts-mcp/build/index.js"],
      "env": { "UTS_IP": "192.168.1.100" }
    }
  }
}
```

Windows (note the escaped backslashes):

```json
{
  "mcpServers": {
    "uni-t-uts": {
      "command": "node",
      "args": ["C:\\path\\to\\uni-t-uts-mcp\\build\\index.js"],
      "env": { "UTS_IP": "192.168.1.100" }
    }
  }
}
```

### Environment variables

| Variable | Description |
|----------|-------------|
| `UTS_IP` | Analyzer hostname or IP. Enables auto-connect and is the default host for the `connect` tool |
| `UTS_PORT` | TCP port, default `5025` |

## First steps

Ask your assistant to:

1. **Identify** the analyzer (`identify`). You should get a line like `UNI-TREND,UTS3036B,<serial>,V1.04.0040`.
2. **Read the current settings** (`get_frequency`, `get_amplitude`, `get_bandwidth`, `get_sweep`, `get_acquisition`).
3. **Change something small** (for example `set_frequency` with a new center and span) and check the returned state and any `warnings`.

To try the tools without an AI client, use the MCP Inspector from the repository:

```sh
UTS_IP=192.168.1.100 npm run inspector      # macOS / Linux
$env:UTS_IP = "192.168.1.100"; npm run inspector   # Windows PowerShell
```

If something does not work, see [Troubleshooting](Troubleshooting).

## Good to know before you start

- The analyzer **ignores every command while a single sweep is running**, so long manual sweep times make other tools time out. See [Instrument Behavior](Instrument-Behavior).
- Call tools **one at a time** for now. Parallel tool calls are not yet made safe ([issue #66](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/66)).
- Some commands are blocked unless explicitly confirmed (reset, network settings, panel lock, file writes). See [Safety and Security](Safety-and-Security).
