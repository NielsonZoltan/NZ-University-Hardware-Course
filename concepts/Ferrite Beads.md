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
- **Analog branch:** digital rail → bead → analog rail, with caps each side. Check the filtered rail for LC peaking at
  bring-up.
- **Caps on the load side** go at the pin, and the filtered rail stays away from switch nodes on every layer.
- **A bead instead of a third regulator.** When a chip's I/O bank needs 1.8 V and a buck already makes 1.8 V with current
  to spare, a bead makes a cleaner branch without the heat of another LDO
  ([[LDO vs Buck - Heat and Efficiency]]). Don't tie the noisy I/O branch to the rail that feeds the PLL, clock and ADC.
- Use one part number for every bead on the board where you can (fewest reels).

## Related
- [[Decoupling Capacitors]]: the C in the pi filter
- [[Power Sequencing]]: the branch inherits its parent rail's timing
- [[I-O Voltage Domains|I/O Voltage Domains]]: why an I/O bank may need its own 1.8 V
- [[Shield Can and Boundary Filtering]]: the same "filter at the boundary" idea for signals

## Check yourself
- Why does a ferrite bead let DC through but not 100 MHz noise?
- Why can a bead branch beat a third LDO for a 1.8 V I/O rail, and what does it *not* give you that an LDO would?
- What is LC peaking and how would you spot it on a scope?
- Why keep a 1.8 V I/O rail apart from the 1.8 V analog rail?

## My notes


## Sources
- Murata BLM18KG series datasheet ENFA0003: the part's curves. Not read for this note.
- Bead behaviour, DC derating, LC peaking: general practice, not checked against a source.
