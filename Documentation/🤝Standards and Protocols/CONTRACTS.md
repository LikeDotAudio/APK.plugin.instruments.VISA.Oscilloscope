# Contracts: INSTRUMENT.Oscilloscope

Every entry, one by one: [Command tables](COMMAND-TABLES.md).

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

## Model folders

A model is a folder that holds `<Model>.gui`. This family has 33. Every folder has `<Model>.gui` and `<Model>.api.json`; the table lists the other files.

| Model | Other files |
|---|---|
| `54641D` | `54641D.komand`, `54641D.qualified.json`, `54641D.scpi.json`, `SOURCES.md`, `commands_tree.md` |
| `DS1104Z` | `DS1104Z.komand`, `DS1104Z.scpi.json`, `SOURCES.md`, `commands_tree.md` |

`<Model>.scpi.json` is the SCPI tree of the model (`_komand/schemas/scpi.schema.json`, checked by `_komand/scpi_paths.py`). Keys used here: `manual`, `model`, `optional`, `roots`, `spellings`, `unresolved`.

## Argument and reply vocabulary of the command tables

- `arg` / `args` keys: `default`, `kind`, `max`, `min`, `unit`, `values`.
- argument `kind` values: `block`, `bool`, `enum`, `integer`, `none`, `numeric`, `string`, `unknown`.
- `returns` keys: `count`, `fields`, `separator`, `type`, `unit`; `returns.type` values: `AARD`, `BLOCK`, `BOOL`, `CRD`, `ERROR`, `NR1`, `NR3`.
- `utopia` marks (the `UTOPIA` stacked read, `_komand/generate_device_apis.py:450`): `54641D` `measure_1`, `54641D` `measure_2`.

## Panel field contract

Keys and values that the files in `gui/` carry, with the line of the first use in that file. The reader column names one place in the code that uses the key.

### `gui/Oscilloscope.cad.json` (836 lines)

- Widget `type`: `OcaBin` :3, `OcaTable` :12.
- Bus topics: `APK.audio/Gui/CaptureDrawing/Oscilloscope/groups` :170 (and 4 more under `APK.audio/Gui/CaptureDrawing/Oscilloscope/`); `APK.audio/System/CapturePoints/Oscilloscope/<serial>/<terminal>` :128 (and 8 more under `APK.audio/System/CapturePoints/Oscilloscope/`).

### `gui/Oscilloscope.json` (3555 lines)

- Widget `type`: `DynamicGraph` :29, `OcaBin` :3, `OcaBlock` :15, `OcaSeparator` :3478, `SelectorSwitch` :2578, `_GuiAcquireLoop` :156, `_GuiActuator` :103, `_GuiButtonToggle` :791, `_GuiButtonToggler` :791, `_GuiDropDownOption` :2868, `_GuiKnob` :1705, `_TextInput` :3533, `_TrapezoidButtonToggler` :1938, `_Value` :623.
- `komand_type`: `do` :17, `nab` :146, `set` :267.
- `sub_path`: `Oscilloscope` :148.
- `command`: `Auto_Scale` :217, `Force_Trigger` :494, `Read_IDN` :3490, `Reset_Device` :3338, `Run` :291, `Set_Channel_Offset` :2436, `Set_Channel_Scale` :2372, `Set_Display` :2030, `Set_Edge_Source` :2621, `Set_Math_Display` :2860, `Set_Math_Offset` :3134, `Set_Math_Operator` :3006, `Set_Math_Scale` :3070, `Set_System_Beeper` :3471, `Set_Timebase_Delay` :1761, `Set_Timebase_Scale` :1697, `Set_Trigger_Level` :2570, `Set_Trigger_Mode` :2676, `Single` :395, `Stop` :343, `channel_settings_${n}` :2033, `math_settings` :2863, `measure_${n}` :617, `timebase_settings` :267, `trigger_settings` :2573, `waveform_${n}` :49.
- `readback`: `Get_System_Beeper` :3474, `channel_settings_${n}` :2033, `math_settings` :2863, `timebase_settings` :267, `timebase_settings,channel_settings_1,channel_settings_2` :267, `trigger_settings` :2573.
- `input_name`: `delay` :1762, `level` :2502, `mode` :799, `offset` :2437, `scale` :39, `source` :47, `state` :2031, `state_bool` :3472, `value` :212.
- `converter`: `bool_on_off` :3473.
- Listen names: `channel_settings_${n}/offset` :2441, `channel_settings_${n}/scale` :2377, `channel_settings_${n}/state` :2035, `math_settings/offset` :3139, `math_settings/operator` :3011, `math_settings/scale` :3075, `math_settings/state` :2865, `measure_${n}/freq` :714, `measure_${n}/vpp` :646, `measure_${n}/vrms` :680, `timebase_settings/delay` :1766, `timebase_settings/scale` :1702, `trigger_settings/level` :2575, `trigger_settings/mode` :2681, `trigger_settings/source` :2626, `waveform_${channels}/samples` :158, `waveform_${n}/samples` :72, `waveform_${n}/xincrement` :56, `waveform_${n}/xorigin` :49.
- Placeholders: `${all_traces}` :108, `${channels}` :158, `${color}` :70, `${n}` :49.

### `gui/Oscilloscope.probe.json` (241 lines)

- Widget `type`: `OcaBin` :3, `OcaBlock` :12, `OcaTable` :36, `_GuiSweepStatus` :22.
- HTTP endpoints: `/api/discovery/sweep` :27, `/api/poke` :62.
- Bus topics: `APK.audio/Gui/CapturePoints/Oscilloscope` :40; `APK.audio/System/CapturePoints/Oscilloscope/<serial>/<terminal>` :216 (and 8 more under `APK.audio/System/CapturePoints/Oscilloscope/`); `APK.audio/System/CapturePoints/Poke` :63; `APK.audio/System/CapturePoints/Sweep` :26.

| Key | First use | A reader |
|---|---|---|
| `command` | `gui/Oscilloscope.json:264` | `AUDIO.komand/src/models.rs:31` |
| `converter` | `gui/Oscilloscope.json:151` | `AUDIO.komand/src/models.rs:35` |
| `enable` | `gui/Oscilloscope.json:146` | `AUDIO.komand/src/models.rs:25` |
| `endpoint` | `gui/Oscilloscope.probe.json:27` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/special/SweepStatus/SweepStatus.jsx:44` |
| `input_name` | `gui/Oscilloscope.json:150` | `AUDIO.komand/src/models.rs:33` |
| `komand_awaits` | `gui/Oscilloscope.json:158` | `ORCHESTRATOR.hunter.VISA/src/instruments/panel_template/bind_readout.rs:71` |
| `komand_handler` | `gui/Oscilloscope.json:145` | `WEB.Frontend-Assets/SRC/FrontEnd/comMQTT/MqttProvider.jsx:82` |
| `komand_listen` | `gui/Oscilloscope.json:49` | `ORCHESTRATOR.hunter.VISA/src/instruments/panel_template/bind_readout.rs:57` |
| `komand_listen_transform` | `gui/Oscilloscope.json:757` | `WEB.Frontend-Assets/SRC/FrontEnd/comMQTT/useMqttState.jsx:283` |
| `komand_nab_on_load` | `gui/Oscilloscope.json:153` | `WEB.Frontend-Assets/SRC/FrontEnd/comMQTT/useMqttState.jsx:112` |
| `komand_readout` | `gui/Oscilloscope.json:3541` | `WEB.Frontend-Assets/SRC/FrontEnd/comMQTT/useMqttState.jsx:144` |
| `komand_type` | `gui/Oscilloscope.json:147` | `AUDIO.komand/src/models.rs:27` |
| `per_channel` | `gui/Oscilloscope.json:149` | `ORCHESTRATOR.hunter.VISA/src/instruments/panel_template/channels/ask_every.rs:29` |
| `poke` | `gui/Oscilloscope.probe.json:61` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/text/OcaTable/OcaTable.jsx:168` |
| `readback` | `gui/Oscilloscope.json:267` | `AUDIO.komand/src/models.rs:50` |
| `refresh` | `gui/Oscilloscope.cad.json:160` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/text/OcaTable/OcaTable.jsx:196` |
| `source` | `gui/Oscilloscope.cad.json:161` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/text/OcaTable/OcaSchematicRail.jsx:36` |
| `stream` | `gui/Oscilloscope.probe.json:63` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/text/OcaTable/OcaTable.jsx:409` |
| `sub_path` | `gui/Oscilloscope.json:148` | `AUDIO.komand/src/models.rs:29` |

KOMAND converters are `mhz_to_hz`, `hz_to_mhz`, `khz_to_hz`, `hz_to_khz`, `v_to_mv`, `mv_to_v`, `bool_on_off`, `bool_to_int`, `bool_off_on`, `bool_1_0` (`AUDIO.komand/src/converters.rs`, `converter_power` and `apply_converter`).

## Audit coverage

Read (2026-12-24): `thing.json`, this page, and the parent library's Python tools, Rust crate and schemas. The 2 command table(s), the files in `gui/` and the `.scpi.json` files were analysed by script (keys, counts, values, line numbers), not read line by line; samples were read by eye. `<Model>.gui` and `api.json` files: counts and keys by script, a sample read. Not read: `README.md` (generated), `commands_tree.md`, most `SOURCES.md`, `.dxf` drawings and any spreadsheet.
