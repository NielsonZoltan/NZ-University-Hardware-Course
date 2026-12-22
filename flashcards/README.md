# Flashcards

Anki cards for the things worth memorising: formulas, rules and key numbers. The explanations live in the concept
notes (`concepts/`); each deck's `description` names its notes. Sync them into Anki (close Anki first):

```sh
python tools/nzu/anki/sync_anki.py --suspend-reference --dry-run
python tools/nzu/anki/sync_anki.py --suspend-reference
```

Cards go under the **NZ Hardware** deck. The file format and priority tags (`p1` know cold, `p2` understand,
`p3` reference) are in `tools/nzu/anki/README.md`. Number folders and files by learning order. New cards have no
`guid` line yet: the first sync or build stamps one. Commit the stamped files.

## Decks (learning order)

| # | Deck | Notes | Cards |
|---|---|---|---|
| 1.1 | Rails and Regulators | [[Decoupling Capacitors]], [[LDO vs Buck - Heat and Efficiency]], [[Power Sequencing]], [[Ferrite Beads]] | 11 |
| 1.2 | Pins, Pulls and Protection | [[I-O Voltage Domains\|I/O Voltage Domains]], [[Pull-up and Pull-down Resistors]], [[Schottky Diode Isolation]], [[ESD and TVS Protection]], [[Trace Current Capacity]] | 12 |
| 1.3 | Power Switches | [[MOSFETs as Power Switches]], [[MOSFET Capacitances and Gate Charge]], [[Kelvin Connections]] | 15 |
| 2.1 | Stack-up and BGA Escape | [[PCB Stack-up]], [[BGA Fan-out and Escape Routing]], [[Vias - Plating, Current and Cost]], [[Castellated Modules]] | 12 |
| 2.2 | Signal Integrity | [[Controlled Impedance]], [[Differential Pairs]], [[Length Matching]], [[Series Termination]] | 8 |
| 3.1 | Paste, Reflow and MSL | [[Solder Paste and Stencils]], [[Reflow Soldering and Profiles]], [[Moisture Sensitivity Level]] | 9 |
| 4.1 | Checks and Coupons | [[ERC, DRC and Netlist Checks]], [[Daisy-Chain Test Coupons]] | 7 |
