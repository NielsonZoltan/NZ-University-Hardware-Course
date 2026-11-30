---
tags: [concept, power, emc]
status: seed
---
# Ferrite Beads

## The idea
A **ferrite bead** is a small part that looks like a resistor but works like a frequency-dependent resistor. At DC it's
almost a short (a fraction of an ohm). At high frequency (tens of MHz up) its impedance rises to hundreds of ohms and it
turns noise into heat. (general practice, not checked against a source)

Put a bead in series with a supply, and caps to ground on each side, and you get a **pi filter** (C – bead – C): DC
passes, high-frequency noise from one side is blocked and shunted to ground before it reaches the other side.

Use it to make a **quiet branch** from a noisy rail: an analog supply from a digital rail, or a clean I/O rail from a
switching regulator's output.

## Why it matters
- A bead is much cheaper and smaller than a second regulator. It adds no heat budget like an LDO does.
- Two traps (general practice, not checked against a source):
  - **DC current lowers its impedance.** Bead ratings drop with DC bias, so a bead sized near its current limit filters
    less.
  - **LC peaking.** A bead plus capacitors is an LC circuit. At its resonance it can *amplify* noise instead of
    removing it. Check the filtered rail at bring-up.

## In our designs
- **Series block** (Module Standard 2, Reusable Blocks B1–B5): +3V3 → FB101 (BLM18KG601SN1D) → analog rail, with caps
  each side. The F28386D rev-2 plan notes "Check +3V3A for LC peaking at bring-up" (Lessons, rev-2 reel table).
- **MONK-STM32N6** (Layout Guide 3.6): FB201 (+1V8_SMPS → VDDA18PMU) and FB202 (+1V8_AON → VDDA18ADC), caps on the
  ball side. The ADC supply is kept away from switch nodes on every layer.
- **MN-45c (2026-11-25): +1V8_IO through FB203.** The octal flash and VDDIO3 needed 1.8 V. The options were a third
  LDO or a branch off the existing 3 A buck. The +3V3 LDO was already over budget
  ([[LDO vs Buck - Heat and Efficiency]]), so +1V8_IO = +1V8_SMPS through FB203, the same BLM18KG601SN1D part as
  FB201/FB202 (one reel). It's kept off +1V8_AON, which feeds the PLL, HSE, ADC and USB analog.
- One part number for every bead on the board follows the fewest-reels rule (MS-07).

## Related
- [[Decoupling Capacitors]]: the C in the pi filter
- [[Power Sequencing]]: the branch inherits its parent rail's timing
- [[I-O Voltage Domains|I/O Voltage Domains]]: why VDDIO3 needed its own 1.8 V
- [[Shield Can and Boundary Filtering]]: the same "filter at the boundary" idea for signals

## Check yourself
- Why does a ferrite bead let DC through but not 100 MHz noise?
- Why is a bead branch better than a third LDO for +1V8_IO, and what does it *not* give you that an LDO would?
- What is LC peaking and how would you spot it on a scope?
- Why keep +1V8_IO off +1V8_AON even though both are 1.8 V?

## My notes


## Sources
- MONK Series - Module Standard v0.2, Section 2; Reusable Blocks v0.1, B1–B5 (FB101).
- MONK Series - Lessons from MONK-F28386D Rev 1, rev-2 reel table (LC peaking check).
- MONK-STM32N6 - Layout Guide v0.11, Section 3.6; Scope and Differences v0.11, MN-45c.
- Murata BLM18KG series datasheet ENFA0003 (NZ Datasheets, Magnetics): the part's curves. Not read for this note.
- Bead behaviour, DC derating, LC peaking: general practice, not checked against a source.
