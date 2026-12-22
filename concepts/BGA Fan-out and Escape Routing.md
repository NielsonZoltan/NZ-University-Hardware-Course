---
tags: [concept, layout, bga]
status: seed
---
# BGA Fan-out and Escape Routing

## The idea
A **BGA** (ball grid array) package has its connections as a grid of solder balls underneath, not pins round the edge.
The **pitch** is the ball spacing (0.8 mm is common on mid-size MCUs). Inner balls are surrounded by other balls, so the
question is how to get every signal *out* of the grid: **escape routing**.

- **Fan-out:** each ball gets a short trace to a via. The common pattern is the **dog-bone**: pad → short neck → via
  placed diagonally between four balls. The via takes the signal to an inner layer.
- **Via-in-pad** puts the via inside the ball's pad instead. It needs the via filled and capped (plated over) or solder
  wicks down the hole. It's needed at fine pitches (0.5 mm and below). (general practice, not checked against a
  source)
- **Escape:** from the vias, traces leave the grid on the inner layers, threading **between** vias. How many traces fit
  between two vias is set by the gap, the trace width and the clearance.

Gap arithmetic:
- 0.45 mm vias on a 0.8 mm grid → gap between vias = 0.8 − 0.45 = **0.35 mm**.
- One trace needs width + 2 × clearance = 0.10 + 2 × 0.125 = **0.35 mm**. So exactly **one 0.10 mm trace per gap**,
  zero margin.
- A line from *n* balls deep uses one gap in each of the n − 1 via columns it crosses. Outer-ring lines leave without
  using a gap.

## Why it matters
Escape capacity, not board area, often sets the layer count. On a module, the order of the balls versus the order of
the edge pads decides whether lines cross.

## In our designs
- **Choose the pitch with the board process in mind.** 0.8 mm fans out with standard vias and one trace between balls.
  0.5 mm tends to need via-in-pad, and 0.4 mm an HDI board (laser micro-vias). Both cost more.
- **We use dog-bones, no via-in-pad, parts on top only.**
- **Escape rules:**
  1. Every ball's via goes through all layers: pick an inner layer per line, with **no added via**.
  2. **Exit at right angles to the BGA edge; turn only outside the ball outline.** A run along a row inside the field
     walls off the balls behind it.
  3. In this escape geometry, choose an exit order that follows the pad order. When crossing is unavoidable in the
     example, the digital line changes layers outside the BGA so the sensitive analog route keeps its return path.
- **Swap pins to untangle.** Where a signal may use any of several balls, reassign balls so their order matches the
  pads. A min-cost assignment script does this well for dozens of GPIO. Only the firmware pin map changes.
- **Decoupling caps compete for the same edge**: not every cap fits in one row round a small BGA body.

## Related
- [[PCB Stack-up]]: which layers the escape can use
- [[Trace Current Capacity]]: power necks inside the escape
- [[Decoupling Capacitors]]: placement priority round the BGA
- [[Daisy-Chain Test Coupons]]: proving the soldering of the same grid

## Check yourself
- Draw a dog-bone fan-out for a 2 × 2 corner of balls.
- With 0.45 mm vias at 0.8 mm pitch and 0.125 mm clearance, what's the widest trace that fits one per gap?
- Why take escape lines toward the edge before turning along it?
- Why may a digital line hop layers to uncross, but an analog line not?
- Why is a pin swap free on a module but expensive on a fixed carrier?

## My notes


## Sources
- Gap arithmetic and escape rules: worked out on our own boards.
- Via-in-pad fill/cap requirement and HDI term: general practice, not checked against a source.
