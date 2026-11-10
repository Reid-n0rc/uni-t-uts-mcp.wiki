# Instrument Behavior

Everything below was observed on a **UNI-T UTS3036B, firmware V1.04.0040**, over LAN, on 2026-11-10. Anything not listed is untested; other UTS models and firmware versions may differ. The full log with the evidence is in [docs/verified-hardware.md](https://github.com/Reid-n0rc/uni-t-uts-mcp/blob/main/docs/verified-hardware.md).

These behaviors are not documented in UNI-T's manuals, and several of them shaped how the server is built.

## Connection basics

- **Raw SCPI over TCP, port 5025.** Commands are LF-terminated (`\n`, `\r\n`, `\r` and even no terminator were all accepted). **Replies end in CRLF**, including the trailer after binary blocks.
- Ports 5024, 23 and 4880 (HiSLIP) are closed. The analyzer also speaks VXI-11 (see [Experimental findings](#experimental-findings-vxi-11)).
- `*IDN?` returns `UNI-TREND,UTS3036B,<serial>,V1.04.0040` (the manufacturer string is `UNI-TREND`, not the manual's `UNI-T Technologies`).
- Status commands that exist: `*OPC?`, `*ESR?`, `*STB?`, `*ESE?`, `*SRE?`, `*CLS`, `:SYSTem:ERRor?` (error queue). Not supported: `:STATus:*`, `:SYSTem:ERRor:NEXT?`, `:SYSTem:VERSion?`.

## Timing quirks that matter

| Quirk | What happens | How the server handles it |
|-------|--------------|---------------------------|
| **Unsupported queries get no reply** | Not an error reply, just silence. The error `-113 "Undefined header"` is queued instead | Every query has a timeout that names the command |
| **Stall after an unsupported query** | The analyzer stops responding for about 2.15 s and keeps only the last line it receives during that time | After a query timeout, the next job is held off until 2.5 s after the failed query was sent |
| **Late stale error** | The `-113` from an unsupported query appears in the error queue about 4 s later, even after `*CLS` | `applyCommands` ignores `-113` for 10 s after a query timeout |
| **Bursts of lines** | Several lines written in the same millisecond can make the instrument queue spurious `-113` errors although the settings are applied | Every command is followed by `*OPC?` and the server waits for the reply before writing again |
| **One reply per burst of queries** | Two queries written back-to-back, or joined with `;`, get one reply | One query at a time; `scpi_query` accepts exactly one |
| **Commands are ignored during a single sweep (raw socket)** | While a single sweep runs, the analyzer silently drops every line it receives (no reply, no error, nothing queued). `*OPC?` does **not** block until the sweep ends | `single_sweep`/`start_sweep` start the sweep, stay silent for the sweep time, then poll `*OPC?` |
| **Long manual sweep times** | Even in continuous mode most commands are dropped | Set the sweep time back to auto (`set_sweep` with `sweep_time_auto: true`) before using other tools |
| **Global error queue** | `:SYSTem:ERRor?` also holds stale errors from earlier operations; `*CLS` clears it | Setters run `*CLS` first so only their own errors are reported |

## Settings behavior

- **Out-of-range values are clamped silently, with no error.** Examples: reference level to -100..30 dBm; scale per division to 0.1..20; attenuation to 0..51 (rounded to an integer); RBW/VBW to 1 Hz..3 MHz and snapped to 1-3-10 steps; sweep points to 11..40001; sweep time to 1 ms..4000 s at full span. Invalid enum values give `-224 "Illegal parameter value"`. That is why every setter reads back and reports `warnings`.
- **Number format:** setters accept bare numbers and unit suffixes (`Hz`, `GHz`, `dBm`, `dB`) alike. A bad suffix is ignored and queues `-131 "Invalid suffix"`.
- **Reference level reads back in the current power unit** and includes the reference level offset. Its maximum depends on attenuation and preamp, so `set_amplitude` sets those first and the level last.
- **Attenuation:** setting a value turns auto off; with auto on, the value follows the reference level and may still show the old value for a moment after auto is turned on.
- **Input impedance:** `:INPut:IMPedance?` gets no reply and its setter is rejected; use the `:SENSe:CORRection:IMPedance:INPut:MAGNitude` alias (read and write).
- **Coupling:** a manual RBW/VBW/sweep time turns its auto flag off; with VBW auto, VBW follows RBW times the ratio; auto RBW follows the span; auto sweep time follows RBW, VBW and span; a manual sweep time reverts to auto after a span change.
- **Trigger:** the source accepts `IMMediate` and `VIDeo` only. Setting the video trigger level switches the source to video, so the level is set first.
- **Detectors:** all five modes are accepted per trace; a manual detector turns that trace's auto flag off.
- **Acquisition:** `:INITiate:CONTinuous` accepts `ON/OFF/1/0`; `:INITiate:IMMediate` and `:RESTart` work; `:INITiate:STOP/PAUSe/RESume` give `-113`. A single sweep takes about the set sweep time.

## Trace data and screenshots (not yet exposed as tools)

- **Trace:** `:TRACe:DATA? TRACE1` returns as many points as `:SWEep:POINts?` (1001 by default). ASCII is comma-separated scientific notation (`-6.112838e+01`), CRLF-terminated, in dBm. `:FORMat REAL32` / `REAL64` give a `#4` block with a 4-digit **byte** length, **big-endian** IEEE 754 values and a CRLF trailer. `:FORMat?` returns `ASC8`, but the setter needs `ASCii`.
- **Screenshot:** `:DISPlay:ZBmp?` and `:DISPlay:DATA?` stop after exactly **144,800 bytes** over LAN, far short of the declared length, whether the sweep runs or not. This is under investigation ([issue #42](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/42)).

## Status byte and SRQ

Real SRQ interrupts are not available over raw TCP, and the polled equivalent does not work on this firmware either: `*ESE 1` / `*SRE 32` with `*OPC` never sets the operation-complete bit (`*ESR?` and `*STB?` stay 0 after a sweep). The only completion signal on the raw socket is the instrument answering again after the sweep.

## Experimental findings: VXI-11

A throwaway prototype (not part of the server) showed the analyzer also serves **VXI-11** (RPC via port 111, the service on a dynamic TCP port) and that it behaves differently from the raw socket:

- Commands and queries sent during a single sweep are **queued, not dropped**.
- Writing `:INITiate:IMMediate` and `*OPC?` and then doing a blocking read returns `1` when the sweep finishes (about 4.09 s for a 4.0 s sweep): a real, non-polling sweep-complete signal.
- True SRQ does not work: the interrupt channel can be set up but the instrument never calls back, and the status byte stays 0.

Whether to add VXI-11 as an optional transport is a proposal: [issue #64](https://github.com/Reid-n0rc/uni-t-uts-mcp/issues/64).
