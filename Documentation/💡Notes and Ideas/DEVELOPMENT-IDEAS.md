# Development ideas — INSTRUMENT.Oscilloscope

← [Notes and Ideas](INDEX.md)

These are directions that the code and its history show. They are not a plan. Roadmap items live only in the APK.audio `roadmap.htm`.

## The channel sweep as one message

`measure_1` and `measure_2` are marked `utopia: reading`, so one message measures CH1 and then CH2.

## One button, one name

`Auto_Scale` exists so that one panel button names one command on both bench oscilloscopes.

## Each model keeps its own tree

The 54641D headers are root-anchored like the DS1104Z headers, so the donors agree (ROAD-3780).

## Digital channels

`54641D.gui` declares 16 digital channels and 2 analog channels.
