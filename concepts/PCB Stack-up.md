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
- **A simple 4-layer module:** **GND / sig / sig / GND**, parts on top only, bottom fully masked, every via tented, no
  power planes. **Update the layout guide in the same commit as a stack-up change**, or the two drift apart.
- **A 6-layer example for a BGA MCU with fast buses:**

  | Layer | Use |
  |---|---|
  | L1 | GND pour + pad-to-via stubs |
  | L2 | Fast signals, between L1 and L3 GND |
  | L3 | GND plane (+ a few slow signals) |
  | L4 | Power (ST's AN5967 Rev 6 12.1 asks a layer dedicated to supplies) |
  | L5 | Slow signals + analog |
  | L6 | GND pour, fully masked |

- **Slow signals may share a ground layer** if the ground stays solid under every fast trace and the slow lines cross
  under them at right angles only.
- **One solid GND, no split.** If the analog pads already sit together, their return currents stay local. A split adds a
  slot that fast lines must not cross.
- **Take the dielectric heights and Dk from the fab's published stack-up**, and record the page and date (CHECKLIST
  Phase 1).

## Related
- [[Controlled Impedance]]: widths come from this geometry
- [[Trace Current Capacity]]: inner copper weight
- [[BGA Fan-out and Escape Routing]]: layers available for escape
- [[Shield Can and Boundary Filtering]]: crossing a wall on an inner layer

## Check yourself
- What's the difference between core and prepreg?
- Why put the fast signals on L2 rather than L5 in the 6-layer example?
- Why is one solid ground usually better than a split one?
- When may slow signals share a ground layer, and what must stay true under the fast traces?
- Why must a layout guide change in the same commit as the stack-up?

## My notes


## Sources
- ST AN5967 Rev 6 12.1 (second-hand: not re-read for this note).
- HW-Project-Template CHECKLIST.md, Phase 1 (copper weights and stack-up).
- Return-current, stripline and symmetry reasoning: general practice, not checked against a source.
