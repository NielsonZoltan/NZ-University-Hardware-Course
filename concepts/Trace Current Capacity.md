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

**IPC-2152** (2009) replaced those charts. It found inner traces are *not* worse than outer ones, and that nearby planes
cool a trace a lot. So IPC-2221B is very conservative for inner layers.

**Worked example** (1 oz, ΔT = 10 °C, 0.5 mm wide): A = 19.7 mil × 1.37 mil ≈ 27 mil².
- Outer: 0.048 × 10^0.44 × 27^0.725 ≈ **1.44 A**.
- Inner (2221B): half that, ≈ **0.72 A**.

## Why it matters
- In a BGA escape the power traces must be thin (0.10–0.5 mm) for short stretches. A check flags those first.
- **Voltage drop** matters as much as heat on a low-voltage core rail: 10 mV is 1.2 % of 0.81 V.
- Inner copper weight is a fab-order choice. Pick it from the currents, early (CHECKLIST Phase 1).

## In our designs
- **`infra/tools/current_check.py`** implements the formula above with k = 0.048 / 0.024, adds an "IPC-2152-ish" column
  that uses the outer k for inner tracks too (a suggestion, Claude 2026-11-24, from IPC-2152's stated finding, not its
  charts), computes IR drop and via count. Pass/fail is the 2221B column unless a decision accepts the other.
  Via rule of thumb shown in the report: "1 A per 0.3 mm drill" (a suggestion, not from a standard). Worked out in [[Vias - Plating, Current and Cost]]: a 0.30 mm hole with 18 µm plating is ≈ 0.7 A at a 10 °C rise by the inner-layer formula (≈ 1 A at 20 °C).
- **MN-34 (approved 2026-11-24):** at the DS14791 worst-case currents (VDDCORE 1.10 A, +1V8_SMPS 0.76 A), short
  0.5 mm inner pieces in the BGA escape fail 2221B (1 oz inner, ΔT 10 °C) but pass the 2152-style reading. Accepted:
  the currents are datasheet maxima and the drops are small (VDDCORE 9.7 mV = 1.2 % of 0.81 V; +1V8_SMPS 30.5 mV).
  VDDCORE trunk doubled on a parallel layer, a second via added. **Order 1 oz inner** (at 0.5 oz VIN also fails and
  drops double).
- **Net-class widths** (Layout Guide 1): VIN 0.6 mm; switch node, +1V8_SMPS, VDDCORE 0.5; +3V3, +1V8_AON 0.3.
- **No power plane** on MONK modules (MN-23, Mik): power is a tree of wide traces on its own layer.

## Related
- [[PCB Stack-up]]: copper weight per layer
- [[BGA Fan-out and Escape Routing]]: why power traces neck down
- [[LDO vs Buck - Heat and Efficiency]]: the currents come from the budget
- [[Vias - Plating, Current and Cost]]: current through a via barrel

## Check yourself
- Write the IPC-2221B formula and say what each term is, with units.
- Why does IPC-2221B give inner traces half the current of outer ones, and what did IPC-2152 find?
- A 0.3 mm outer trace, 1 oz, ΔT 10 °C: roughly how many amps? (≈ 1.0 A)
- Why was MN-34 accepted even though some segments failed IPC-2221B?
- Why does IR drop matter more on a 0.8 V rail than on a 5 V rail?

## My notes


## Sources
- MONK-STM32N6 `infra/tools/current_check.py` docstring (IPC-2221B 2012 Section 6.2 / Figure 6-4 fit; IPC-2152
  finding; copper 34.8 µm/oz).
- MONK-STM32N6 - Scope and Differences v0.11, MN-23, MN-34; Layout Guide v0.11, Section 1 and checklist row 11.
- HW-Project-Template CHECKLIST.md, Phase 1 and Phase 3 (current check).
- Worked numbers: arithmetic on the formula above (Claude).
