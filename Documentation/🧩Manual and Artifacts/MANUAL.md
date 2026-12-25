# Manual: Oscilloscope instruments

← [Manual and Artifacts](INDEX.md) · [Repo README](../../README.md)

## Purpose

This repository describes 33 oscilloscopes for the APK.audio bench. It holds their panel, their records and their command specifications.

## Before you start

- You need a running APK.audio system with the VISA plugin.
- The oscilloscope must be reachable over LAN, GPIB, USB or serial.
- Command tables in this family: 54641D, DS1104Z.

## Install and start

The family is data. You do not start it on its own.

1. Clone the parent repository with its submodules.
2. Keep this folder at `INSTRUMENT.Oscilloscope/` below the parent.
3. Start the APK.audio stacks that copy the instrument library.
4. Open the OS in a browser.

The node image and the OS API image hold a copy of the library. A change shows only after you build those images again.

## Operate

1. Find the oscilloscope in the OS Instruments tab.
2. Open its touch panel.
3. Push AUTO SCALE, or set the time base on the TIME tab.
4. Set volts per division and offset on the AMPLITUDE tab.
5. Set the trigger source, type and level.
6. Push GET BOTH TRACES or GET CH1 TRACE on the DATASET tab.
7. Push RUN, STOP or SINGLE to control the acquisition.
8. Open the MATH tab for math traces.

## Screen description

The tabs are DATASET, TIME, AMPLITUDE, MATH and SETUP. Long tabs continue on more pages.

![The 54641D panel template, drawn by the Touch Panel runner from its BIM part. The picture has no connected unit.](../%F0%9F%93%B8Shots/panel-54641D.png)

*The 54641D panel template, drawn by the Touch Panel runner from its BIM part. The picture has no connected unit.*

![Also a template with no unit: the AMPLITUDE tab of the 54641D panel.](../%F0%9F%93%B8Shots/panel-54641D-amplitude.png)

*Also a template with no unit: the AMPLITUDE tab of the 54641D panel.*

The red NO BUS mark and the TEMPLATE mark show that the page sends nothing.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The beeper button does not act as expected on a 54641D | The 54641D table does not declare `Set_System_Beeper`, so KOMAND borrows the form of another table | Check the result on the instrument |
| A protection clear command is never sent | The manual has two protection paths and the table does not choose | A person must pick one before use |
| A measurement command returns an error on a Rigol | The DS1000Z uses `:MEASure:ITEM?` | Use the DS1104Z table |
| The panel does not appear | The node holds an older copy of the library | Build the node image again |
| A new panel edit disappears | The panels are generated from the BIM library | Edit the BIM part, then run the panel generator |

## Limits

- Only the 54641D and DS1104Z have `.komand` tables.
- The other models borrow the 54641D table. Most of those commands are unproven on them.
- Z204 is a reference model. It is not a product that you can buy.
