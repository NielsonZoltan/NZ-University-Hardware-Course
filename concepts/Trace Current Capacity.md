---
tags: [concept, layout, power, thermal]
status: seed
---
# Trace Current Capacity

## The idea
A copper trace has resistance. Current through it makes heat (I²R) and a voltage drop (IR). Too narrow a trace for its
current gets hot and drops voltage before the load.

How much current a trace may carry depends on its **cross-section** (width × copper thickness) and the **temperature
rise** you allow. Copper thickness is given in **ounces**: 1 oz/ft² ≈ 34.8 µm (≈ 1.37 mil).

**IPC-2221B** (the classic chart, Section 6.2 / Figure 6-4, as a curve fit):

$$I = k \cdot \Delta T^{0.44} \cdot A^{0.725}$$

- I in amps, ΔT = temperature rise in °C, A = cross-section in mil² (1 mil = 0.0254 mm).
- **k = 0.048 for outer layers, 0.024 for inner layers.** Inner traces get half the current: the old chart assumed
  buried copper can't cool.

**IPC-2152** (2009) gives sizing guidance based on test boards. Layer position, nearby copper planes, board thickness
and materials all affect temperature rise. The older fixed inner-layer penalty is a rough estimate.

**Worked example** (1 oz, ΔT = 10 °C, 0.5 mm wide): A = 19.7 mil × 1.37 mil ≈ 27 mil².
- Outer: 0.048 × 10^0.44 × 27^0.725 ≈ **1.44 A**.
- Inner (2221B): half that, ≈ **0.72 A**.

## Why it matters
- In a BGA escape the power traces must be thin (0.10–0.5 mm) for short stretches. A check flags those first.
- **Voltage drop** matters as much as heat on a low-voltage core rail: 10 mV is 1.2 % of 0.81 V.
- Inner copper weight is a fab-order choice. Pick it from the currents, early (CHECKLIST Phase 1).

## In our designs
- **Script the check.** Ours applies the formula above to every power net, adds a column that uses the outer k for inner
  tracks too (a suggestion from IPC-2152's stated finding, not its charts), and computes IR drop and via count. Pass/fail
  is the 2221B column unless a recorded decision accepts the other.
  For a via, estimate its resistance separately from a trace's and check how it dissipates heat into the surrounding
  layout. See [[Vias - Plating, Current and Cost]] for the barrel-resistance calculation.
- **Short necks in a BGA escape** often fail 2221B on inner layers but pass the 2152-style reading. Before accepting one,
  check that the current is a real worst case and the voltage drop is small. If not, double the trace on a parallel layer
  or add a via.
- **Choose inner copper early.** At 0.5 oz the drops double compared with 1 oz.
- **Power without a plane:** a tree of wide traces on its own layer works on a small module.

## Related
- [[PCB Stack-up]]: copper weight per layer
- [[BGA Fan-out and Escape Routing]]: why power traces neck down
- [[LDO vs Buck - Heat and Efficiency]]: the currents come from the budget
- [[Vias - Plating, Current and Cost]]: current through a via barrel

## Check yourself
- Write the IPC-2221B formula and say what each term is, with units.
- How can nearby copper planes change the temperature of traces with the same cross-section and current?
- A 0.3 mm outer trace, 1 oz, ΔT 10 °C: roughly how many amps? (≈ 1.0 A)
- When is it reasonable to accept a short segment that fails IPC-2221B?
- Why does IR drop matter more on a 0.8 V rail than on a 5 V rail?

## My notes


## Sources
- IPC-2221B 2012 Section 6.2 / Figure 6-4 (curve fit); [The Value of IPC-2152](https://www.ipc.org/system/files/technical_resource/E7%26S22_03.pdf); copper 34.8 µm/oz.
- HW-Project-Template CHECKLIST.md, Phase 1 and Phase 3 (current check).
- Worked numbers: arithmetic on the formula above (Claude).
