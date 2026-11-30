---
tags: [concept, layout, signal-integrity]
status: seed
---
# Length Matching

## The idea
On a parallel bus (several data lines plus a clock or strobe), the receiver samples all data lines on the same clock
edge. If one line is much longer, its bit arrives late and may be sampled wrong. **Length matching** makes the lines
nearly the same electrical length so their bits arrive together.

- **Skew** = the difference in arrival time. On FR-4 with Dk ≈ 4.1, signals travel ≈ 15 cm/ns, so **1 mm ≈ 7 ps**
  and 1.27 mm ≈ 8.5 ps (arithmetic from c / √Dk).
- **Package length** counts too: the wire inside the chip from die to ball differs per ball. Good tools add it.
- Short lines are lengthened with **serpentines** (meanders, the zig-zags you see on DDR boards). In KiCad: Route →
  Tune Length.
- Match within a group (data + strobe + clock). Unrelated groups needn't match each other.

## Why it matters
At 200 MHz DDR (data on both clock edges) a bit lasts 2.5 ns. The chips' setup and hold times eat most of that, so the
board gets only a small share. The tighter the timing, the tighter the match.

## In our designs
- **Rev 1 XSPI octal flash** (MN-41, Layout Guide 3.8, from ST's DK MB1939 sheet 7):
  - **DQS, IO0–IO7 and CLK length-matched within 1.27 mm (50 mil), including package length.**
  - **NCS within ±19 mm (750 mil) of CLK.** Chip select changes slowly relative to data, so its rule is loose.
  - 45–55 Ω, no plane gaps under it. Regenerate the length table after placement (Net Inspector; Route → Tune Length).
- **ST's general rule** (AN5967 Rev 6 14.4, quoted in Scope §5 Layers row): < 120 mm, clock matched to data within
  ±10 mm, **no vias or serpentines on clocks**. So you lengthen the *data* lines, not the clock.
- **Placement first:** U201 was rotated 180° so the XSPI balls face the flash (Layout Guide 3.0). Short, parallel runs
  need far less meandering.
- **RMII** (Layout Guide 3.8): "group together, similar lengths", ETH_REF_CLK first and shortest. At 50 MHz the budget
  is loose.

## Related
- [[Controlled Impedance]]: meanders must keep impedance
- [[Differential Pairs]]: matching inside a pair
- [[Series Termination]]: the CLK resistor is part of the same bus
- [[BGA Fan-out and Escape Routing]]: the routes that need matching

## Check yourself
- What is skew, and roughly how many ps is 1 mm of trace?
- Why must package length be included for the XSPI match?
- Why is NCS allowed ±19 mm when data lines get 1.27 mm?
- Why lengthen data lines rather than the clock?
- How did rotating U201 help the length match?

## My notes


## Sources
- MONK-STM32N6 - Scope and Differences v0.11: §5 Layers row (AN5967 Rev 6 14.4), MN-41 (ST MB1939 sheet 7 notes).
- MONK-STM32N6 - Layout Guide v0.11, Sections 3.0 and 3.8; Rev 1 Memory Options §6.
- Bit time and ps-per-mm: arithmetic (Claude). Serpentine practice: general practice, not checked against a source.
