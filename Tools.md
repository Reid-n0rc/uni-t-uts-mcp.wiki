# Tools

All 20 tools, grouped. This page summarizes the repository's [tools-reference.md](https://github.com/Reid-n0rc/uni-t-uts-mcp/blob/main/docs/tools-reference.md), which is the authoritative reference. SCPI syntax for each command is in the [programming guide](https://github.com/Reid-n0rc/uni-t-uts-mcp/blob/main/docs/programming-guide.md).

## Rules that apply to every tool

- **Tools never throw.** Failures come back as error results with an actionable message that names the command involved. A timeout names the command; a malformed reply quotes the reply.
- **Setters validate first.** Invalid input is rejected before anything is sent. Then the server clears the instrument's error queue (`*CLS`), sends each command synced with `*OPC?`, checks `:SYSTem:ERRor?`, reads the state back and reports differences in `warnings`.
- **The analyzer clamps silently.** An out-of-range value is not an error on this instrument. The read-back tells you what it actually took, for example `stop_hz adjusted by the instrument: requested 9000000000 Hz, now 3600000000 Hz`.
- **Instrument errors** are returned with their code and text, and say the settings may be partially applied.
- **Read-only tools** (every `get_*`, `identify`, `scpi_query`) are marked with `readOnlyHint`.
- **Units:** frequencies are in Hz, levels in dBm unless a different power unit is selected, times in seconds.

## Connection

| Tool | What it does |
|------|--------------|
| `connect` | Connect over raw SCPI/TCP and verify with `*IDN?`. Optional `host` (hostname or IP) and `port` (1-65535); defaults come from `UTS_IP` / `UTS_PORT` (then 5025) |
| `disconnect` | Disconnect; safe when not connected |
| `identify` | Read `*IDN?`. A reply that is empty or does not have four comma-separated fields is an error that quotes the reply |

If `UTS_IP` is set the server connects automatically at startup; a failed auto-connect is logged and does not stop the server.

## Raw SCPI

Escape hatches for commands that do not have a dedicated tool.

### `scpi_query`

Send **one** SCPI query (it must end in `?`) and return the reply. Read-only: anything that is not a single query is refused.

| Parameter | Description |
|-----------|-------------|
| `command` | e.g. `*IDN?`, `:SWEep:POINts?` |
| `timeout_ms` | 1-120000; default 5000 (text) or 30000 (block) |
| `reply` | `text` (default) or `block` to read an IEEE 488.2 `#` binary block, returned as base64 (first 64 KiB shown; larger replies are marked truncated) |

Only one query per call: the analyzer answers a `;`-joined line of queries with a single reply. Unsupported queries get no reply and time out, and the instrument then ignores the next few seconds of traffic (see [Instrument Behavior](Instrument-Behavior)).

### `scpi_command`

Send a command with no reply. Queries are refused. Like every setter it clears the error queue, syncs with `*OPC?` and then checks `:SYSTem:ERRor?`, so an error such as `-131 Invalid suffix` is returned naming the command.

| Parameter | Description |
|-----------|-------------|
| `command` | e.g. `:FREQuency:CENTer 1 GHz` |
| `confirm` | Must be `true` to send a command on the safety denylist (see [Safety and Security](Safety-and-Security)). Only set it with the user's approval |

Commands containing CR/LF, control characters or non-ASCII text, unterminated quotes, or malformed `#` blocks are refused.

## Frequency

### `get_frequency` (read-only)

Returns JSON: `center_hz`, `span_hz`, `start_hz`, `stop_hz`, `center_step_hz`, `center_step_auto`, `offset_hz`.

### `set_frequency`

Frequency parameters are coupled, so choose **one group per call**; the result is re-read and anything the instrument changed is listed in `warnings`.

| Parameter | Description |
|-----------|-------------|
| `center_hz` (> 0), `span_hz` (> 0) | Center and/or span (span is set first). `center`/`span` cannot be mixed with `start`/`stop` |
| `start_hz` (>= 0), `stop_hz` (> 0) | Start and/or stop; with both, `start_hz` must be less than `stop_hz` |
| `full_span`, `zero_span` | Full span or zero span; cannot be combined with center/span/start/stop |
| `center_step_hz` (> 0), `center_step_auto` | Center step; a manual step turns auto off (the two cannot be combined) |
| `offset_hz` | Frequency offset |

## Amplitude

### `get_amplitude` (read-only)

Returns JSON: `reference_level` (in the current `power_unit`), `power_unit` (`dBm`, `dBmV`, `dBuV`, `V`, `W`), `scale_per_div_db`, `scale_type` (`logarithmic`/`linear`), `reference_level_offset_db`, `attenuation_db`, `attenuation_auto`, `preamp`, `input_impedance_ohm`.

### `set_amplitude`

All parameters optional, at least one required.

| Parameter | Description |
|-----------|-------------|
| `power_unit` | `dBm`, `dBmV`, `dBuV`, `V`, `W` (applied first) |
| `reference_level` | In the unit in effect after the call. In dBm the instrument accepts -100 to 30; the maximum also depends on attenuation and preamp |
| `scale_per_div_db` | 0.1-20 |
| `scale_type` | `logarithmic` or `linear` |
| `reference_level_offset_db` | Clamped to +-327.6; included in the reference level read-back |
| `attenuation_db` | Integer 0-51; turns automatic attenuation off |
| `attenuation_auto` | Automatic attenuation (not with `attenuation_db`); the automatic value follows the reference level and may lag a moment |
| `preamp` | Preamplifier on/off |
| `input_impedance_ohm` | 50 or 75 (a correction setting, set through the `:SENSe:CORRection` alias) |

Commands are sent in dependency order (unit, preamp, attenuation, impedance, scale, offset, then reference level) because the reference level is limited by the attenuation and preamp.

## Bandwidth, sweep and detector

Every setter here re-reads the state and lists adjusted values in `warnings`.

### `get_bandwidth` / `set_bandwidth`

Returns/sets `rbw_hz`, `rbw_auto`, `vbw_hz`, `vbw_auto`, `vbw_rbw_ratio`, `filter_shape` (`gaussian` or `flattop`). A manual value turns the matching auto flag off, so `rbw_hz` together with `rbw_auto=true` is rejected (likewise for VBW). RBW/VBW snap to 1-3-10 steps and clamp to 1 Hz..3 MHz on the UTS3036B; while VBW is auto it follows RBW times the ratio.

### `get_sweep` / `set_sweep`

Returns/sets `sweep_points` (integer 11-40001; this is the trace length), `sweep_time_s` (1 ms-4000 s; turns auto off), `sweep_time_auto`, `sweep_time_rule` (`normal`/`accuracy`), `sweep_type` (`sweep`/`fft`), `sweep_type_auto`, `trigger_source` (`immediate`/`video`) and `trigger_video_level_dbm` (-170..30). External trigger is rejected by the instrument and not offered. Changing the span or RBW recomputes automatic sweep time, so re-read after changing them.

### `get_detector` / `set_detector`

Per trace 1-6 (`:SENSe:DETector:TRACe<n>`). `get_detector` takes an optional `trace`; `set_detector` takes `trace` plus a `detector` (`sample`, `positive`, `negative`, `normal`, `average`; turns auto off for that trace) or `auto`.

## Acquisition

While a single sweep runs, the instrument ignores every command, so these tools stay silent for the sweep time and then poll `*OPC?`. `:INITiate:STOP/PAUSe/RESume` are rejected by the instrument and are not offered.

| Tool | What it does |
|------|--------------|
| `get_acquisition` (read-only) | `continuous` (true = continuous, false = single), `sweep_time_s`, `sweep_time_auto` |
| `set_acquisition` | Set `continuous`, re-read, warn on mismatch |
| `single_sweep` | Switch to single mode, run one sweep and wait until it completes so a trace can be read. Optional `timeout_s` (default sweep time + 10 s). **Leaves the instrument in single mode** |
| `start_sweep` | `:INITiate:IMMediate` (default) or `:INITiate:RESTart`. In single mode it waits for completion by default (`wait`); in continuous mode the sweep is restarted, not awaited, with a warning |
| `wait_for_sweep_complete` | Wait for a sweep started with `start_sweep(wait: false)`; nothing else can be sent meanwhile |

## Not implemented yet

Trace data, trace configuration, markers, measurements (channel power, OBW, ACPR, ...), the screenshot tool, limit lines and tracking generator. See the [Roadmap](Roadmap).
