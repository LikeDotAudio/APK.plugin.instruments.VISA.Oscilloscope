# Contracts: INSTRUMENT.Oscilloscope

← [Repo README](../../README.md)

Paths that start with `_komand/` or name another stack are in the parent repository or in the APK.audio tree. Line numbers are as of this page.

## `thing.json` (authored)

| Field | Value here |
|---|---|
| `family` | `Oscilloscope` |
| `folder` | `INSTRUMENT.Oscilloscope` |
| `roles` | inputs, metering, monitoring |
| `about` | Oscilloscopes: waveforms on screen and measurements on them. |
| `no_box` | `Z204`: it is the generic Z-series reference model the family's models inherit from, not an instrument anyone can buy. |

Read by `_komand/family_sdk_docs.py` (`_komand/family_sdk_docs.py:391`) and by WEB.OsApi at `/api/instrument/families`.

## Family entry in the parent `manifest.json`

- `tab` = `2_Oscilloscope`. The leading digit fixes the port lane (`_komand/generate_device_apis.py:159`).
- `bim.models`: 32 keys that map a model name to a BIM part.

## `<Model>.gui` (model record)

Schema: `_komand/schemas/gui.schema.json`. Required: `model`, `manufacturer`, `type`, `notes`. Keys used in this family: `model`, `channels`, `manufacturer`, `type`, `notes`, `vocabulary`, `digital_channels`, `domains`.
`manufacturer`, `type` and `notes` must agree with `_komand/knownDevices.json` (`_komand/generate_device_apis.py:75`).

## `<Model>.komand` (command table)

Schema: `_komand/schemas/komand.schema.json` and `command.schema.json`. Top level: `model`, `family`, `set`, `do`, `rig`, `nab`.
Each command: `scpi`, `description`; optional `scpiFast`, `arg`, `args`, `returns`, `group`, `subsystem`, `notes`, `unverified`, `alias_of`, `retired`, `retired_because`, `model_only`, `utopia`.
The AUDIO.komand agent loads the file (`AUDIO.komand/src/repository.rs:121`).

| Table | set | do | rig | nab | unverified | retired |
|---|---:|---:|---:|---:|---:|---:|
| 54641D | 375 | 106 | 1 | 171 | 540 | 1 |
| DS1104Z | 1364 | 63 | 0 | 373 | 1727 | 1 |

### `<Model>.qualified.json` (bench evidence)

Files: `54641D.qualified.json`. Keys: `model`, `family`, `compiled`, `source`, `units`, `commands`, `refused`, `grab_qualified`.
Written by `_komand/compile_grab.py`; the generator makes `GRAB` from it (`_komand/generate_device_apis.py:386`).

## `<Model>.api.json` (generated)

Top level: `api_version`, `model`, `family`, `manufacturer`, `notes`, `inherited_from`, `service`, `transport`, `verb_mapping`, `summary`, `endpoints`. Do not edit it.

| Model | Port | Commands from | get | set | nab | rig | do |
|---|---:|---|---:|---:|---:|---:|---:|
| 54622D | 15200 | `54641D` | 157 | 374 | 171 | 1 | 106 |
| 54641D | 15201 | own table | 157 | 374 | 178 | 1 | 106 |
| DHO804 | 15202 | `54641D` | 157 | 374 | 171 | 1 | 106 |
| DS1054Z | 15203 | `54641D` | 157 | 374 | 171 | 1 | 106 |
| DS1074Z | 15204 | `54641D` | 157 | 374 | 171 | 1 | 106 |
| DS1104Z | 15205 | own table | 354 | 1364 | 373 | 0 | 62 |
| DS1104Z Plus | 15206 | `54641D` | 157 | 374 | 171 | 1 | 106 |
| DS7014 | 15207 | `54641D` | 157 | 374 | 171 | 1 | 106 |
| DSO9064A | 15208 | `54641D` | 157 | 374 | 171 | 1 | 106 |
| DSO9104A | 15209 | `54641D` | 157 | 374 | 171 | 1 | 106 |
| DSOS054A | 15210 | `54641D` | 157 | 374 | 171 | 1 | 106 |
| DSOS104A | 15211 | `54641D` | 157 | 374 | 171 | 1 | 106 |
| DSOX1102G | 15212 | `54641D` | 157 | 374 | 171 | 1 | 106 |
| DSOX2002A | 15213 | `54641D` | 157 | 374 | 171 | 1 | 106 |
| DSOX4024A | 15214 | `54641D` | 157 | 374 | 171 | 1 | 106 |
| HMO1002 | 15215 | `54641D` | 157 | 374 | 171 | 1 | 106 |
| MDO3014 | 15216 | `54641D` | 157 | 374 | 171 | 1 | 106 |
| MDO4000C | 15217 | `54641D` | 157 | 374 | 171 | 1 | 106 |
| MSO24 | 15218 | `54641D` | 157 | 374 | 171 | 1 | 106 |
| MSO44 | 15219 | `54641D` | 157 | 374 | 171 | 1 | 106 |
| MSO5074 | 15220 | `54641D` | 157 | 374 | 171 | 1 | 106 |
| MSO54 | 15221 | `54641D` | 157 | 374 | 171 | 1 | 106 |
| MSO64 | 15222 | `54641D` | 157 | 374 | 171 | 1 | 106 |
| MSOX3014T | 15223 | `54641D` | 157 | 374 | 171 | 1 | 106 |
| MXO4 | 15224 | `54641D` | 157 | 374 | 171 | 1 | 106 |
| RTB2002 | 15225 | `54641D` | 157 | 374 | 171 | 1 | 106 |
| RTB2004 | 15226 | `54641D` | 157 | 374 | 171 | 1 | 106 |
| RTH1002 | 15227 | `54641D` | 157 | 374 | 171 | 1 | 106 |
| RTM3004 | 15228 | `54641D` | 157 | 374 | 171 | 1 | 106 |
| TBS1052B | 15229 | `54641D` | 157 | 374 | 171 | 1 | 106 |
| TBS2000B | 15230 | `54641D` | 157 | 374 | 171 | 1 | 106 |
| TDS2024C | 15231 | `54641D` | 157 | 374 | 171 | 1 | 106 |
| Z204 | 15232 | `54641D` | 157 | 374 | 171 | 1 | 106 |

The port is `15000 + 2 * 100 + model index` (`_komand/generate_device_apis.py:115`). It is an address in the specification. No per-model process listens on it.

### HTTP (served by WEB.OsApi)

- `GET /api/instrument/api?model=<Model>&family=Oscilloscope`: the whole command surface.
- `GET /api/instrument/Oscilloscope/<Model>`, `…/<verb>/<command>`, `…/health`: descriptions only.
- `GET /api/instrument/status?protocol=visa&resource=…`: one discovered box and its write topic.
- `POST /api/instrument/send`: one SCPI command; the reply returns in the response.
- Each `api.json` also names `/ws/instrument/Oscilloscope/<Model>` and `/run/apk/instruments/Oscilloscope.<Model>.sock` (`_komand/generate_device_apis.py:195`).

### Instrument transport (outbound)

VISA resource templates for LAN, raw socket, HiSLIP, GPIB, USB and serial. Socket ports: raw SCPI 5025, HiSLIP 4880, VXI-11 111, telnet 5024 (`_komand/generate_device_apis.py:138`).

## Bus (MQTT)

| Topic | Direction | Retained | Payload |
|---|---|---|---|
| `APK.audio/Gui/Komands/Oscilloscope/<Command>` | in | no | `{"command": …}` or a control value |
| `<control>/config` | in | as the panel sends it | `komand_handler`: `enable`, `komand_type`, `command`, `model`, `input_name`, `target` |
| `APK.audio/System/Protocols/visa/Device/Oscilloscope/<Model>/<Dev>/Write` | out to the box | no | SCPI text |
| `…/<Dev>/Reading/<command>` | out | yes | the split reply |
| `APK.audio/System/Gui/Panels/<device>` | out | yes | the stamped panel |

KOMAND never acts on a retained publish (`AUDIO.komand/src/mqtt.rs:10`). The device root is defined at `PLUGIN.VISA/SRC/src/bus_topics.rs:28`. Panels are published at `ORCHESTRATOR.hunter.VISA/src/instruments/present.rs:183`.

## Panel files (`gui/`)

Files: `Oscilloscope.cad.json`, `Oscilloscope.dxf`, `Oscilloscope.json`, `Oscilloscope.probe.json`.

- `Oscilloscope.json`: an OCA-style tree (`OcaBin`, `OcaBlock`, fields). The orchestrator stamps it once per device.
- `.cad.json`, `.probe.json`, `.dxf`: the drawing, its probe points and the DXF export.
- Commands that the panel files name: `Auto_Scale`, `Force_Trigger`, `Read_IDN`, `Reset_Device`, `Run`, `Set_Channel_Offset`, `Set_Channel_Scale`, `Set_Display`, `Set_Edge_Source`, `Set_Math_Display`, `Set_Math_Offset`, `Set_Math_Operator`, `Set_Math_Scale`, `Set_System_Beeper`, `Set_Timebase_Delay`, `Set_Timebase_Scale`, `Set_Trigger_Level`, `Set_Trigger_Mode`, `Single`, `Stop`, `channel_settings_${n}`, `math_settings`, `measure_${n}`, `timebase_settings`, `trigger_settings`, `waveform_${n}`.

The panels and tables come from the BIM part (ROAD-3565). `generate_panels.py --check` in DATABASE.server.BIM compares them.
At the time of this page it reports these files as different from BIM: `54641D/54641D.komand`. A regeneration would replace them.

## Checks

- `python3 _komand/generate_device_apis.py --check`
- `python3 _komand/family_sdk_docs.py --check Oscilloscope`
- `_komand/check.sh` runs all checks of the library.

## External standards

- SCPI-99: header paths, short forms and the `;` path rule (`_komand/scpi_paths.py`).
- IEEE 488.2: common commands such as `*IDN?`; `*IDN?` goes last in a stacked message.
- VISA resource strings for LAN, GPIB, USB and serial.
