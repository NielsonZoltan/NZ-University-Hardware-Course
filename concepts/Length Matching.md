---
tags: [concept, layout, signal-integrity]
status: seed
---
# Length Matching

## The idea
On a parallel bus (several data lines plus a clock or strobe), the receiver samples all data lines on the same clock
edge. If one line is much longer, its bit arrives late and may be sampled wrong. **Length matching** makes the lines
nearly the same electrical length so their bits arrive together.

- **Skew** = the difference in arrival time. In FR-4 stripline with Dk ≈ 4.1, signals travel ≈ 15 cm/ns, so **1 mm ≈ 7 ps**
  and 1.27 mm ≈ 8.5 ps (arithmetic from c / √Dk).
- **Package length** counts too: the wire inside the chip from die to ball differs per ball. Good tools add it.
- Short lines are lengthened with **serpentines** (meanders, the zig-zags you see on DDR boards). In KiCad: Route →
  Tune Length.
- Match within a group (data + strobe + clock). Unrelated groups needn't match each other.

## Why it matters
At 200 MHz DDR (data on both clock edges) a bit lasts 2.5 ns. The chips' setup and hold times eat most of that, so the
board gets only a small share. The tighter the timing, the tighter the match.

## In our designs
- **Octal flash at 200 MHz DDR**, from ST's dev kit (MB1939 sheet 7):
  - **DQS, IO0–IO7 and CLK length-matched within 1.27 mm (50 mil), including package length.**
  - **NCS within ±19 mm (750 mil) of CLK.** Chip select changes slowly relative to data, so its rule is loose.
  - 45–55 Ω, no plane gaps under it. Regenerate the length table after placement (Net Inspector; Route → Tune Length).
- **ST's XSPI guidance** (AN5967 Rev 7 §14.4.3): traces under 120 mm, match the data group within ±10 mm, minimise vias,
  and avoid clock serpentines.
- **Placement first:** rotate the MCU so the bus's balls face the memory. Short, parallel runs need far less meandering.
- **RMII:** group together, similar lengths, the reference clock first and shortest. At 50 MHz the budget is loose.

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
- How does rotating the MCU help the length match?

## My notes


## Sources
- ST MB1939 sheet 7 notes; [ST AN5967 Rev 7, §14.4.3](https://www.st.com/resource/en/application_note/an5967-getting-started-with-hardware-development-for-stm32n6-mcus-stmicroelectronics.pdf).
- Bit time and ps-per-mm: arithmetic (Claude). Serpentine practice: general practice, not checked against a source.
