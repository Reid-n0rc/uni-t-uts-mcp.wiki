# uni-t-uts-mcp

A [Model Context Protocol](https://modelcontextprotocol.io/) (MCP) server that lets an AI assistant control a **UNI-T UTS series spectrum analyzer** (UTS1000B/T, UTS3000B) over your local network. It talks SCPI over a raw TCP socket (port 5025), so there are no VISA drivers to install.

> **Status (2026-11-10):** under active development. The 20 tools listed below work and are verified on a **UNI-T UTS3036B, firmware V1.04.0040**, over LAN. Trace data, markers, measurements and the screenshot tool are not implemented yet. Nothing has been published to npm or as a Docker image yet, so you run it from source (see [Getting Started](Getting-Started)).

## What you can do today

| Group | Tools |
|-------|-------|
| Connection | `connect`, `disconnect`, `identify` |
| Raw SCPI | `scpi_query`, `scpi_command` (with a confirm-required safety denylist) |
| Frequency | `get_frequency`, `set_frequency` |
| Amplitude | `get_amplitude`, `set_amplitude` |
| Bandwidth, sweep, detector | `get_bandwidth`, `set_bandwidth`, `get_sweep`, `set_sweep`, `get_detector`, `set_detector` |
| Acquisition | `get_acquisition`, `set_acquisition`, `start_sweep`, `single_sweep`, `wait_for_sweep_complete` |

Example requests to your assistant once the server is connected:

- "Identify the analyzer and show me its current frequency, amplitude and bandwidth settings."
- "Set the center to 100 MHz with a 10 MHz span and a 10 kHz RBW."
- "Set the reference level to -20 dBm with 5 dB per division."
- "Take a single sweep and tell me when it is finished."

Every setter reads the instrument back and tells you when the analyzer changed or clamped a value (this unit clamps silently), and reports instrument errors with their code and text.

## Wiki pages

- [Getting Started](Getting-Started): requirements, installing from source, configuring your MCP client
- [Tools](Tools): every tool with its parameters and behavior
- [Instrument Behavior](Instrument-Behavior): what was verified on the real analyzer, including the quirks that shape the design
- [Architecture](Architecture): how the server is built and how a tool call flows through it
- [Safety and Security](Safety-and-Security): the command denylist and how to report vulnerabilities
- [Troubleshooting](Troubleshooting): common problems and what they mean
- [Development](Development): workflow, tests, adding a tool, hardware testing rules
- [Roadmap](Roadmap): what is done and what is next

## Repository docs

The wiki is a friendly overview. The detailed, versioned references live in the repository:

- [docs/tools-reference.md](https://github.com/Reid-n0rc/uni-t-uts-mcp/blob/main/docs/tools-reference.md)
- [docs/verified-hardware.md](https://github.com/Reid-n0rc/uni-t-uts-mcp/blob/main/docs/verified-hardware.md)
- [docs/programming-guide.md](https://github.com/Reid-n0rc/uni-t-uts-mcp/blob/main/docs/programming-guide.md) (SCPI syntax extracted from the UNI-T manuals)
- [docs/references.md](https://github.com/Reid-n0rc/uni-t-uts-mcp/blob/main/docs/references.md) (manual links)
- [Roadmap issue #1](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/1)

If the wiki and the repository docs ever disagree, the repository docs are authoritative.

## License

[MIT](https://github.com/Reid-n0rc/uni-t-uts-mcp/blob/main/LICENSE)
