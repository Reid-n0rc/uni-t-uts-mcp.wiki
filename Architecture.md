# Architecture

TypeScript, stdio MCP server, built on the [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk). The layout follows [siglent-sds-mcp](https://github.com/MagnusJohansson/siglent-sds-mcp); the implementation is original.

```
MCP client (Claude, Inspector, ...)
        |  stdio
        v
src/index.ts ── createServer() in src/server.ts ── registers the tool groups
        |
        v
src/tools/*.ts   one file per tool group; validate input, call helpers, return results
        |
        v
src/instrument.ts   applyCommands (*CLS, send, check error queue), strict reply parsing, warnings helpers
src/acquisition.ts  sweep start/complete synchronization
src/errors.ts       error-queue drain
src/scpi.ts         number/bool formatting and parsing, the safety denylist
        |
        v
src/connection.ts   raw SCPI over TCP: serialized queue, *OPC? sync, timeouts, hold-off, binary blocks
src/blocks.ts       IEEE 488.2 "#" block parser (handles LF and CRLF trailers)
        |
        v
TCP port 5025 on the analyzer
```

Other files: `src/autoconnect.ts` (connect from `UTS_IP`/`UTS_PORT` at startup, never throws) and `src/target.ts` (host and port validation).

## The connection layer

`UtsConnection` (`src/connection.ts`) is a singleton that turns the analyzer's quirks (see [Instrument Behavior](Instrument-Behavior)) into predictable behavior:

- **One serialized queue** for commands and queries. A command is never written in the middle of a pending query.
- **Commands are synced with `*OPC?`.** After each command it waits for the `*OPC?` reply before anything else is written (default timeout 3 s). A command can opt out (`sync: false`), which the sweep helper does.
- **Every query has a timeout** (default 5 s text, 30 s binary) that names the command.
- **Hold-off after a timeout:** the next job waits until 2.5 s after the failed query was sent, because the instrument stalls after an unsupported query.
- **`msSinceQueryTimeout()`** lets callers recognize stale `-113` errors posted after an unsupported query.
- **Binary replies** (`queryBinary`) use the block parser and swallow a late CR/LF trailer so it can never be read as the next reply.
- **Input hygiene:** a command containing CR/LF, control characters or non-ASCII is refused before sending, so one call can never smuggle a second command.
- Pending and queued jobs are rejected cleanly when the connection is closed or lost; "not connected" tells the user to call `connect`.

## Anatomy of a setter call

Taking `set_frequency` as the example:

1. **Validate** the arguments (nothing is sent if they are invalid; coupled parameter groups cannot be mixed).
2. **`applyCommands`** sends `*CLS`, then each command (each synced with `*OPC?`), then reads `:SYSTem:ERRor?` until it reports no error. Errors from the instrument become an error result with their code and text; a failure part-way lists the commands already sent.
3. **Read the state back** with strict parsers (`queryNumber`, `queryBool`, `queryParsed`).
4. **Compare** requested and actual values and return the state plus `warnings` for anything the instrument changed or clamped.

Getters are the same idea without steps 1 to 2: strict parsing, a malformed or empty reply is an error that names the command and quotes the reply, and a getter that fails part-way never returns partial data.

## Sweep synchronization

`src/acquisition.ts` implements the only completion signal that works on the raw socket: start the sweep without the usual `*OPC?` sync, stay silent for the sweep time read from `:SENSe:SWEep:TIME?`, then poll `*OPC?` with a short timeout until the first reply. The timeout defaults to the sweep time plus 10 s, which also covers a sweep waiting for a video trigger.

## Error handling standard

Required of every tool and enforced by a contract test:

1. Tools never throw; failures are error results with actionable messages.
2. Setters validate, apply with `applyCommands`, read back, and report adjusted values as warnings.
3. Getters parse strictly and fail whole rather than return partial data.
4. Multi-step operations that change temporary state restore it (try/finally), and say so if restoring fails.
5. Connection problems (not connected, closed, timeout, write failure) each have a distinct message.
6. Hardware behavior (clamp vs error vs ignored) is documented per tool.
7. Every tool has failure-mode tests.

`tests/integration/tool-contract.test.ts` runs every registered tool against a fake connection under not-connected, timeout, write-failure, garbage-reply, empty-reply, instrument-error and part-way-failure modes, and fails if a tool is missing from its table. A second test fails if a registered tool has no section in `docs/tools-reference.md`.

## Known limitations

- **Parallel tool calls are not yet atomic.** Each command and query is serialized, but a tool's multi-step sequence is not, so two simultaneous calls can interleave. Tracked in [issue #66](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/66).
- **One instrument at a time** (a single connection). Multiple instruments are a proposal: [issue #67](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/67).
- **Raw TCP only.** An optional VXI-11 transport is a proposal: [issue #64](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/64).
