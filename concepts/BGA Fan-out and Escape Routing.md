---
tags: [concept, layout, bga]
status: seed
---
# BGA Fan-out and Escape Routing

## The idea
A **BGA** (ball grid array) package has its connections as a grid of solder balls underneath, not pins round the edge.
The **pitch** is the ball spacing (0.8 mm on the STM32N6 VFBGA178). Inner balls are surrounded by other balls, so the
question is how to get every signal *out* of the grid: **escape routing**.

- **Fan-out:** each ball gets a short trace to a via. The common pattern is the **dog-bone**: pad → short neck → via
  placed diagonally between four balls. The via takes the signal to an inner layer.
- **Via-in-pad** puts the via inside the ball's pad instead. It needs the via filled and capped (plated over) or solder
  wicks down the hole. It's needed at fine pitches (0.5 mm and below). (general practice, not checked against a
  source)
- **Escape:** from the vias, traces leave the grid on the inner layers, threading **between** vias. How many traces fit
  between two vias is set by the gap, the trace width and the clearance.

Gap arithmetic (Layout Guide 3.12, measured on the N6 board):
- 0.45 mm vias on a 0.8 mm grid → gap between vias = 0.8 − 0.45 = **0.35 mm**.
- One trace needs width + 2 × clearance = 0.10 + 2 × 0.125 = **0.35 mm**. So exactly **one 0.10 mm trace per gap**,
  zero margin.
- A line from *n* balls deep uses one gap in each of the n − 1 via columns it crosses. Outer-ring lines leave without
  using a gap. About 13 gaps per side per layer.

## Why it matters
Escape capacity, not board area, often sets the layer count. On a module, the order of the balls versus the order of
the edge pads decides whether lines cross.

## In our designs
- **Package pitch choice** (MN-01): 0.8 mm is "the only pitch that fans out with standard 4-layer vias and one trace
  between balls". 0.4 mm meant an HDI board (laser micro-vias); 0.5 mm meant via-in-pad. Both ruled out.
- **Dog-bone, no via-in-pad, parts top only** (Scope §7.0): 0.10 mm necks, 0.45/0.2 mm dog-bone vias inside the BGA
  (Layout Guide 1). Via-in-pad filled (VIPPO) is parked for a later mezzanine series (O-27).
- **Escape rules** (Layout Guide 3.12):
  1. Every ball's via goes through all layers: pick L2, L4 or L5 per line, with **no added via**.
  2. **Exit at right angles to the BGA edge; turn only outside the ball outline.** A run along a row inside the field
     walls off the balls behind it.
  3. Going round the BGA, exit order must match pad order round the board edge, or two lines must cross. A **digital**
     line hops (2 vias, outside the BGA); **analog never hops**.
- **Ball swaps to untangle** (a module can route any ball to any pad): MN-24 swapped four ADC balls so their order
  matched the pads (no crossings, no vias); MN-25/25b permuted 35 GPIO-only nets over their balls by a min-cost
  assignment: escape cost −21 %, then path length 1665 → 1204 mm. Firmware pin map only, no carrier change.
- **Decoupling caps compete for the same edge** (MN-22): not every cap fits in one row round a 12 mm body.

## Related
- [[PCB Stack-up]]: which layers the escape can use
- [[Trace Current Capacity]]: power necks inside the escape
- [[Decoupling Capacitors]]: placement priority round the BGA
- [[Daisy-Chain Test Coupons]]: proving the soldering of the same grid

## Check yourself
- Draw a dog-bone fan-out for a 2 × 2 corner of balls.
- With 0.45 mm vias at 0.8 mm pitch and 0.125 mm clearance, what's the widest trace that fits one per gap?
- Why must lines leave the BGA at right angles?
- Why may a digital line hop layers to uncross, but an analog line not?
- Why is a pin swap free on a module but expensive on a fixed carrier?

## My notes


## Sources
- MONK-STM32N6 - Layout Guide v0.11, Sections 1 and 3.12.
- MONK-STM32N6 - Scope and Differences v0.11: MN-01, MN-22, MN-24, MN-25, MN-25b, §7.0, O-27.
- Via-in-pad fill/cap requirement and HDI term: general practice, not checked against a source.
