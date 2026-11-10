# Roadmap

Live status is always in the [roadmap issue #1](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/1). This page is a snapshot taken on **2026-11-10** and may lag behind it.

## Working today

Connection, raw SCPI, frequency, amplitude, bandwidth/sweep/detector and acquisition tools (20 tools in all), verified on a UTS3036B, with a contract test that enforces the error handling standard and a test that every tool is documented.

## Next up (in order)

1. **Trace configuration and trace data** (T5, T6): trace types and averaging, then trace fetch with a computed frequency axis (ASCII, REAL32/REAL64)
2. **Markers** (T7, T8): set, query, peak search; delta, noise, N-dB, counter
3. **Measurements** (T9a, T9b): channel power, OBW, then ACPR, TOI, C/N, harmonics
4. **Screenshot** (T10), blocked on the 144,800-byte transfer limit investigation (#42)
5. **Optional:** limit lines (T11) and tracking generator (T12; the test unit has its tracking generator output looped to the RF input, so this can be verified live)
6. **Docs and release prep** (D1-D4): quick start for npx and Docker, manual testing guide, a full hardware verification pass, a publish dry run
7. **Hardware-free CI/CD pipeline** (#35): a recorded-response simulator, release automation, validated once against hardware

Cross-cutting work: cross-platform support (#62), concurrency safety for parallel tool calls (#66), and two proposals awaiting a decision: a VXI-11 transport (#64) and multiple instruments (#67).

## Open issues
- [#14](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/14) T5: Trace configuration tools _(needs-hardware)_
- [#15](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/15) T6: Trace data fetch with frequency axis _(needs-hardware)_
- [#16](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/16) T7: Marker tools (set, query, peak search) _(needs-hardware)_
- [#17](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/17) T8: Marker function tools (delta, noise, N-dB, counter) _(needs-hardware)_
- [#18](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/18) T9a: Measurement tools - channel power and OBW _(needs-hardware)_
- [#19](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/19) T9b: Measurement tools - ACPR, TOI, C/N, harmonics _(needs-hardware)_
- [#20](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/20) T10: Screenshot tool _(needs-hardware)_
- [#21](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/21) T11 (optional): Limit line tools _(needs-hardware, optional)_
- [#22](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/22) T12 (optional): Tracking generator tools _(needs-hardware, optional)_
- [#23](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/23) D1: Tools reference and README quick start
- [#24](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/24) D2: Manual testing guide
- [#25](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/25) D3: Hardware verification pass _(needs-hardware)_
- [#26](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/26) D4: Verify npm and Docker publish workflows (dry run)
- [#35](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/35) CI/CD: hardware-free automated pipeline, validated against hardware _(needs-hardware)_
- [#42](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/42) Investigate screenshot transfer truncated at 144,800 bytes over LAN _(needs-hardware)_
- [#62](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/62) Cross-platform support: CI on Linux, macOS and Windows, fixtures, scripts, docs
- [#64](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/64) Proposal: VXI-11 transport (blocking *OPC? sweep sync, commands are not dropped during a sweep) _(needs-hardware, proposal)_
- [#66](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/66) Concurrency safety: atomic tool operations under parallel tool calls
- [#67](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/67) Proposal: support multiple instruments at once (connection registry) _(proposal)_

## Completed issues
- [#2](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/2) P1: Probe SCPI basics on hardware (terminators, status, error queue) _(needs-hardware)_
- [#3](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/3) P2: Probe trace data and screenshot formats on hardware _(needs-hardware)_
- [#4](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/4) F1: CI workflow, vitest config and test helpers
- [#5](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/5) F2: Binary block parser (src/blocks.ts)
- [#6](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/6) F3: SCPI helpers and safety denylist (src/scpi.ts)
- [#7](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/7) F4: SCPI TCP connection with query queue (src/connection.ts)
- [#8](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/8) F5: Server entry and connection tools (connect, disconnect, identify)
- [#9](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/9) F6: Raw SCPI tools (scpi_query, scpi_command) with denylist
- [#10](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/10) T1: Frequency tools _(needs-hardware)_
- [#11](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/11) T2: Amplitude tools _(needs-hardware)_
- [#12](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/12) T3: Bandwidth, sweep and detector tools _(needs-hardware)_
- [#13](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/13) T4: Acquisition tools (single/continuous sweep and completion sync) _(needs-hardware)_
- [#31](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/31) Harden command denylist: embedded terminators, *SAV, string/block parsing
- [#33](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/33) CI: move workflows off Node 20 (actions, runtime, Dockerfile)
- [#34](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/34) SECURITY.md and private vulnerability reporting
- [#41](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/41) Block parser and connection: handle CRLF after blocks and replies
- [#45](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/45) Connection: pace commands with *OPC? and hold off after unsupported-query stalls _(needs-hardware)_
- [#47](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/47) Ignore stale -113 errors posted after an unsupported query _(needs-hardware)_
- [#50](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/50) Disable CodeRabbit on this repo
- [#58](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/58) Error handling standard and tool contract test for all instrument operations
- [#60](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/60) Keep docs current: docs coverage test, README status and layout
- [#63](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/63) Live-hardware check of the error handling standard (follow-up to #58) _(needs-hardware)_
