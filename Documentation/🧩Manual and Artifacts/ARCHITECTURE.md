# Architecture — INSTRUMENT.Oscilloscope

← [Manual and Artifacts](INDEX.md)

33 models, 2 command tables, ports 15200 to 15232.

```
INSTRUMENT.Oscilloscope/
  thing.json          roles on the bench (authored)
  gui/                Oscilloscope.cad.json Oscilloscope.dxf Oscilloscope.json Oscilloscope.probe.json
  <Model>/            <Model>.gui and <Model>.api.json ; with a table also .komand, .scpi.json, commands_tree.md, SOURCES.md
  Documentation/      wiki; SDK.md and SDK/ are generated
```

Models: 54622D, 54641D, DHO804, DS1054Z, DS1074Z, DS1104Z, DS1104Z Plus, DS7014, DSO9064A, DSO9104A, DSOS054A, DSOS104A, DSOX1102G, DSOX2002A, DSOX4024A, HMO1002, MDO3014, MDO4000C, MSO24, MSO44, MSO5074, MSO54, MSO64, MSOX3014T, MXO4, RTB2002, RTB2004, RTH1002, RTM3004, TBS1052B, TBS2000B, TDS2024C, Z204.

## Flow

1. DATABASE.server.BIM holds one part for each model. Its panel generator writes the files here.
2. `_komand/generate_device_apis.py` writes each `api.json` from the model table, or from the donor `54641D`.
3. The images of NODE.BareMetal, DISCOVERY.Engine and WEB.OsApi copy the library.
4. The orchestrator stamps one panel for each discovered box and publishes it retained.
5. A press reaches KOMAND on the bus. KOMAND writes SCPI to the write topic of the box. The VISA plugin does the exchange.
6. KOMAND publishes the reply retained under `Reading/<command>`.

## SDK pages

`_komand/family_sdk_docs.py` writes `README.md`, `SDK.md` and one page for each model. The box connectors on each page come from the BIM part.
