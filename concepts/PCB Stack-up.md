---
tags: [concept, layout]
status: seed
---
# PCB Stack-up

## The idea
A multilayer PCB is a sandwich: copper layers separated by insulating **dielectric**. The **stack-up** is the recipe:
how many copper layers, what each one carries (ground, power, signals), how thick each copper and dielectric layer is,
and the dielectric's **Dk** (relative permittivity, how much it slows signals and raises capacitance).

- **Core**: a rigid, pre-cured dielectric sheet with copper on both sides.
- **Prepreg**: glass cloth with uncured resin that glues the cores and outer foils together when pressed.

What a good stack-up gives you (general practice, not checked against a source):
- **Every fast signal next to a solid ground plane.** Its return current flows in the plane right under the trace.
  A gap in that plane forces the return around, making a loop that radiates and picks up noise.
- **Signals between two planes** (stripline) are the best shielded.
- **A symmetric stack** (mirrored about the middle) so the board doesn't warp in reflow.

## Why it matters
The stack-up fixes the trace widths for [[Controlled Impedance]], how much current inner copper carries
([[Trace Current Capacity]]), how many lines escape a BGA, and the board's price. Changing it late means re-checking
all of those.

## In our designs
- **MONK series as built** (Module Standard 8): 4 layers, **GND / sig / sig / GND**, parts on top only, bottom fully
  masked, every via tented. No power planes (Mik). This superseded an older GND-plane / power-trace plan, and the
  F28386D Layout Guide wasn't updated (Lessons L1): **update the layout guide in the same commit as a stack-up change**.
- **MONK-STM32N6, 6 layers** (Layout Guide 1, approved Landon 2026-11-18):

  | Layer | Use |
  |---|---|
  | L1 | GND pour + pad-to-via stubs |
  | L2 | Fast signals (clock, RMII, XSPI, SD clocks, SWD, SPI_CLK), between L1 and L3 GND |
  | L3 | GND plane + slow signals (MN-26) |
  | L4 | Power trees only (MN-23; AN5967 Rev 6 12.1 asks a layer dedicated to supplies) |
  | L5 | Slow signals + analog |
  | L6 | GND pour, fully masked |

- **MN-26 (Mik):** "below ~133 kHz there is no need to sandwich signals between ground planes", so slow nets may use
  L3, but L3 stays solid GND under every L2 fast trace (≥ 0.4 mm each side), and slow L3 lines cross under L2 at right
  angles only.
- **MN-27: one solid GND, no split.** Andrew asked about analog/digital separation. The analog pads already sit
  together, so their return currents stay local; a split would add a slot that fast lines must not cross.
- **MN-35: fab stack JLC06161H-3313**, 1 oz inner: L1–L2 prepreg 0.0994 mm Dk 4.1, L2–L3 core 0.55 mm Dk 4.6, mirrored
  L4–L6. Taken from the fab's published stack-ups with the page and date recorded (CHECKLIST Phase 1).

## Related
- [[Controlled Impedance]]: widths come from this geometry
- [[Trace Current Capacity]]: inner copper weight
- [[BGA Fan-out and Escape Routing]]: layers available for escape
- [[Shield Can and Boundary Filtering]]: crossing a wall on an inner layer

## Check yourself
- What's the difference between core and prepreg?
- Why put the fast signals on L2 rather than L5 on the N6 board?
- Why did MN-27 reject a split ground plane?
- What did Mik's 133 kHz remark allow, and what did it *not* allow?
- Why must a layout guide change in the same commit as the stack-up?

## My notes


## Sources
- MONK Series - Module Standard v0.2, Section 8; Lessons from MONK-F28386D Rev 1, L1.
- MONK-STM32N6 - Layout Guide v0.11, Section 1; Scope and Differences v0.11, MN-23, MN-26, MN-27, MN-35 (citing
  AN5967 Rev 6 12.1 and jlcpcb.com/impedance read 2026-11-24).
- HW-Project-Template CHECKLIST.md, Phase 1 (copper weights and stack-up).
- Return-current, stripline and symmetry reasoning: general practice, not checked against a source.
