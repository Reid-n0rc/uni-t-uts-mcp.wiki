# Roadmap

The live plan is the [roadmap issue #1](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/1), a checklist of the work that is left. The lists below are generated from the issue tracker whenever the wiki is rebuilt, so they track the project without anyone editing this page.

What is already in place: connection, raw SCPI, frequency, amplitude, bandwidth, sweep, detector, acquisition, trace configuration, trace data and marker tools, tool calls that are safe to run in parallel, a VXI-11 transport next to raw TCP, install from npm, the release tarball, git tag or Docker image, and tests plus continuous integration on Linux, macOS and Windows. The screenshot tool works over VXI-11. What is still to come is mostly measurements.

## Open issues (11)

- [#1](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/1) \[Epic\] Roadmap: UNI-T UTS MCP server _(epic, plan-approved)_
- [#25](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/25) D3: Hardware verification pass _(docs, needs-hardware, plan-approved)_
- [#172](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/172) Automate front-panel lock detection and local-return so tests need no human _(plan-approved)_
- [#173](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/173) Research: analog demodulation support _(documentation, plan-approved)_
- [#174](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/174) Research: EMI function support _(documentation, plan-approved)_
- [#176](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/176) EMI-1: Live probe: can the EMI module be entered, and what does the switch do _(needs-hardware, proposal)_
- [#177](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/177) EMI-2: Module model in the fake analyzer and module tools \(get/select\_instrument\_module\) _(tool, proposal)_
- [#178](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/178) EMI-3: Module guard for the existing SA tools _(proposal)_
- [#179](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/179) EMI-4: get\_emi\_settings \(read-only EMI snapshot\) _(tool, proposal)_
- [#180](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/180) EMI-5: set\_emi\_scan\_table _(tool, proposal)_
- [#181](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/181) EMI-6: set\_emi\_measurement \(standard, sequence, detectors, dwell, averaging, search\) _(tool, proposal)_

## Completed issues (86)

- [#2](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/2) P1: Probe SCPI basics on hardware \(terminators, status, error queue\) _(phase-0, needs-hardware, plan-approved)_
- [#3](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/3) P2: Probe trace data and screenshot formats on hardware _(phase-0, needs-hardware, plan-approved)_
- [#4](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/4) F1: CI workflow, vitest config and test helpers _(foundation, plan-approved)_
- [#5](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/5) F2: Binary block parser \(src/blocks.ts\) _(foundation, plan-approved)_
- [#6](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/6) F3: SCPI helpers and safety denylist \(src/scpi.ts\) _(foundation, plan-approved)_
- [#7](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/7) F4: SCPI TCP connection with query queue \(src/connection.ts\) _(foundation, plan-approved)_
- [#8](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/8) F5: Server entry and connection tools \(connect, disconnect, identify\) _(foundation, plan-approved)_
- [#9](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/9) F6: Raw SCPI tools \(scpi\_query, scpi\_command\) with denylist _(foundation, plan-approved)_
- [#10](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/10) T1: Frequency tools _(tool, needs-hardware, plan-approved)_
- [#11](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/11) T2: Amplitude tools _(tool, needs-hardware, plan-approved)_
- [#12](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/12) T3: Bandwidth, sweep and detector tools _(tool, needs-hardware, plan-approved)_
- [#13](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/13) T4: Acquisition tools \(single/continuous sweep and completion sync\) _(tool, needs-hardware, plan-approved)_
- [#14](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/14) T5: Trace configuration tools _(tool, needs-hardware, plan-approved)_
- [#15](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/15) T6: Trace data fetch with frequency axis _(tool, needs-hardware, plan-approved)_
- [#16](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/16) T7: Marker tools \(set, query, peak search\) _(tool, needs-hardware, plan-approved)_
- [#17](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/17) T8: Marker function tools \(delta, noise, N-dB, counter\) _(tool, needs-hardware, plan-approved)_
- [#18](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/18) T9a: Measurement tools - channel power and OBW _(tool, needs-hardware, plan-approved)_
- [#19](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/19) T9b: Measurement tools - ACPR, TOI, C/N, harmonics _(tool, needs-hardware, plan-approved)_
- [#20](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/20) T10: Screenshot tool _(tool, needs-hardware, plan-approved)_
- [#21](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/21) T11 \(optional\): Limit line tools _(tool, needs-hardware, optional, plan-approved)_
- [#22](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/22) T12 \(optional\): Tracking generator tools _(tool, needs-hardware, optional, plan-approved)_
- [#23](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/23) D1: Tools reference and README quick start _(docs, plan-approved)_
- [#24](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/24) D2: Manual testing guide _(docs, plan-approved)_
- [#26](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/26) D4: Verify npm and Docker publish workflows \(dry run\) _(docs, plan-approved)_
- [#31](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/31) Harden command denylist: embedded terminators, \*SAV, string/block parsing _(foundation, plan-approved, security)_
- [#33](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/33) CI: move workflows off Node 20 \(actions, runtime, Dockerfile\) _(foundation, plan-approved)_
- [#34](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/34) SECURITY.md and private vulnerability reporting _(docs, plan-approved, security)_
- [#35](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/35) CI/CD: hardware-free automated pipeline, validated against hardware _(foundation, needs-hardware, plan-approved)_
- [#41](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/41) Block parser and connection: handle CRLF after blocks and replies _(foundation, plan-approved)_
- [#42](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/42) Investigate screenshot transfer truncated at 144,800 bytes over LAN _(tool, needs-hardware, plan-approved)_
- [#45](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/45) Connection: pace commands with \*OPC? and hold off after unsupported-query stalls _(foundation, needs-hardware, plan-approved)_
- [#47](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/47) Ignore stale -113 errors posted after an unsupported query _(foundation, needs-hardware, plan-approved)_
- [#50](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/50) Disable CodeRabbit on this repo _(foundation, plan-approved)_
- [#58](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/58) Error handling standard and tool contract test for all instrument operations _(foundation, plan-approved)_
- [#60](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/60) Keep docs current: docs coverage test, README status and layout _(docs, plan-approved)_
- [#62](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/62) Cross-platform support: CI on Linux, macOS and Windows, fixtures, scripts, docs _(foundation, docs, plan-approved)_
- [#63](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/63) Live-hardware check of the error handling standard \(follow-up to \#58\) _(foundation, needs-hardware, plan-approved)_
- [#64](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/64) Proposal: VXI-11 transport \(blocking \*OPC? sweep sync, commands are not dropped during a sweep\) _(foundation, needs-hardware, plan-approved, proposal)_
- [#66](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/66) Concurrency safety: atomic tool operations under parallel tool calls _(foundation, plan-approved)_
- [#67](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/67) Proposal: support multiple instruments at once \(connection registry\) _(foundation, plan-approved)_
- [#69](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/69) GitHub Pages landing page in the Jazz design style _(docs, plan-approved)_
- [#70](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/70) Keep the wiki and project site in sync with repo docs automatically _(docs, plan-approved)_
- [#71](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/71) VXI-11 V1: Transport abstraction under UtsConnection \(raw unchanged\) _(foundation, plan-approved)_
- [#72](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/72) VXI-11 V2: Dependency-free ONC RPC/XDR client and portmapper, with fake RPC server _(foundation, plan-approved)_
- [#73](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/73) VXI-11 V3: VXI-11 core channel client and fake VXI-11 instrument _(foundation, plan-approved)_
- [#74](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/74) VXI-11 V4: Wire VXI-11 as a selectable transport; blocking \*OPC? sweep sync _(foundation, needs-hardware, plan-approved)_
- [#75](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/75) VXI-11 V5: Hardware verification, default transport decision and docs _(foundation, needs-hardware, plan-approved)_
- [#80](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/80) Replace the old single-sweep jargon with plain wording \(site, docs, wiki\) _(docs, plan-approved)_
- [#82](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/82) Site: reframe the "field notes" section around what the server does for you _(docs, plan-approved)_
- [#83](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/83) Install: make every instruction truthful today, plus a config printer _(docs, plan-approved)_
- [#84](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/84) Release 0.1.0 prep: dry run, checklist, npm/Docker \(publish gated on maintainer go-ahead\) _(docs, plan-approved)_
- [#85](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/85) Auto-discovery: discover\_instruments tool and connect host=auto \(no IP needed\) _(docs, plan-approved)_
- [#86](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/86) Claude Desktop one-click install: MCP bundle \(.mcpb\) _(docs, plan-approved)_
- [#87](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/87) Claude Code plugin and marketplace entry _(docs, plan-approved)_
- [#88](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/88) Add-to-client section: per-client configs and one-click links \(README, site, wiki\) _(docs, plan-approved)_
- [#91](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/91) Site: synthwave soundtrack that autoplays \(first gesture if blocked\), generated in the browser _(docs, plan-approved)_
- [#92](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/92) Release v0.1.0: version bump, changelog, tag, publish and verify _(docs, plan-approved)_
- [#99](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/99) Site soundtrack: higher BPM \(about 124\), more driving groove, ?bpm= tuning override _(docs, plan-approved)_
- [#103](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/103) Security: sanitize untrusted issue text in the wiki sync \(markdown injection and sync DoS\) _(docs, plan-approved, security)_
- [#105](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/105) Flip install docs to the live npm package _(docs, plan-approved)_
- [#106](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/106) Site hero: anchor the marker.exe readout to the trace peak instead of a lone corner window _(docs, plan-approved)_
- [#108](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/108) npm-publish.yml: support trusted publishing \(no token\) via NPM\_TRUSTED\_PUBLISHING variable _(foundation, plan-approved)_
- [#111](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/111) Site: social preview image \(Open Graph and Twitter card\) and meta tags _(docs, plan-approved)_
- [#114](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/114) Release v0.2.0: version bump, changelog, docs pins, tag, publish and verify _(docs, plan-approved)_
- [#116](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/116) Actions hardening: pin all actions to commit SHAs and require it \(allowlist already applied\) _(foundation, plan-approved, security)_
- [#118](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/118) Site soundtrack: default tempo 136 BPM \(maintainer pick: highest\) _(docs, plan-approved)_
- [#124](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/124) CI: test coverage reporting with Codecov _(plan-approved)_
- [#127](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/127) VXI-11: first write of a new process right after a previous VXI-11 session sometimes times out \(5.5 s\) and drops the lin… _(plan-approved)_
- [#128](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/128) VXI-11 SRQ: implement the interrupt channel and find what makes the analyzer raise it _(plan-approved)_
- [#133](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/133) measure: span left at 8 MHz once after harmonics then TOI although restore reported success _(plan-approved)_
- [#134](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/134) Release 0.3.0 _(plan-approved)_
- [#139](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/139) Correct the VXI-11 SRQ / status byte documentation
- [#143](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/143) Wiki and site still say limit lines and the tracking generator are not implemented
- [#145](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/145) CI: dependency audit, npm updates and flaky-test policy _(foundation, plan-approved)_
- [#146](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/146) Stateful instrument simulator and stdio end-to-end tests for every tool _(foundation, plan-approved)_
- [#147](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/147) Simulator conformance suite and documented hardware validation _(foundation, needs-hardware, plan-approved)_
- [#148](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/148) Required status checks on the protect-main ruleset \(maintainer action\) _(foundation, plan-approved)_
- [#150](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/150) Fake UTS measurement modes and stdio end-to-end entries for the measurement tools _(foundation, plan-approved)_
- [#152](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/152) Document the front-panel lock behaviour of the UTS3036B
- [#155](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/155) Using the analyzer puts it in remote mode and locks the front panel until Esc is pressed; fix the end-of-run rule and te…
- [#157](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/157) Release 0.4.0
- [#161](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/161) measure does not restore the tracking generator; generator unavailable in measurement modes _(plan-approved)_
- [#163](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/163) Multi-instrument 1/4: InstrumentRegistry and UTS\_INSTRUMENTS _(foundation, plan-approved)_
- [#164](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/164) Multi-instrument 2/4: connect/disconnect/identify take name, list\_instruments tool _(foundation, plan-approved)_
- [#165](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/165) Multi-instrument 3/4: optional instrument argument on every tool _(foundation, plan-approved)_
- [#166](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/166) Multi-instrument 4/4: two-fake concurrency tests, auto-discovery interplay, docs _(foundation, plan-approved)_
