---
tags: [concept, layout, signal-integrity]
status: seed
---
# Controlled Impedance

## The idea
At slow speeds a trace is just a wire. When a signal's edge is fast compared with the time it takes to travel down the
trace, the trace behaves as a **transmission line**: the edge travels as a wave, and every change along the way
reflects part of it back.

A transmission line has a **characteristic impedance** Z0 (in ohms). It isn't a resistance you can measure with a
meter; it's the ratio of voltage to current in the travelling wave. It's set by geometry:
- trace **width** (wider → lower Z0),
- **height** above the reference plane (higher → higher Z0),
- the dielectric's **Dk**,
- whether the trace is on the surface (**microstrip**) or between two planes (**stripline**).

**Controlled impedance** means choosing the width for your stack-up so Z0 hits a target (often 50 Ω single-ended,
90 Ω or 100 Ω for differential pairs) and keeping it the same along the run: same width, solid plane underneath.

**Speed:** signals travel at about c / √Dk. For Dk ≈ 4.1 that's ≈ 15 cm per ns. (arithmetic; general practice)

**When does it matter?** A common rule: if the trace is shorter than about a sixth of the distance the edge travels
during its rise time, reflections settle before they matter. (general practice, not checked against a source)

## Why it matters
- A mismatch (a gap in the plane, a change of width, a stub) reflects part of the edge back: ringing, false clocking,
  extra emissions.
- Fabs sell a tested impedance service (they measure coupons and adjust). It costs extra.

## In our designs
- **Target:** AN5967 Rev 6 14.4: **50 Ω ± 10 %** for the fast buses (stated for SDMMC/FMC, applied to XSPI and RMII);
  < 120 mm long; no vias or serpentines on clocks (Scope §5, Layers row). XSPI 45–55 Ω (ST DK MB1939 sheet 7, MN-41).
- **MN-35 (approved 2026-11-24): impedance by width, no paid service.** XSPI and RMII are 0.10 mm on L2 and L5:
  asymmetric stripline (IPC-2141) ≈ 53 Ω against the near plane, ≈ 51 Ω at 1 oz. JLC's published impedance stacks are
  0.5 oz inner only, so we take the geometry but don't buy the tested ±10 %.
- **Reference gaps, measured:** `layout_study/ref_check.py` found 30 % of the L2 fast length has neither L1 nor L3
  solid GND within ±0.2 mm, in gaps ≤ 2.9 mm (BGA and flash via fields), where Z0 rises toward ~85 Ω. Accepted because
  the gaps are electrically short: "a 1 ns edge spans ~15 cm"; the runs are 25–32 mm.
- **Firmware link:** set XSPI and RMII GPIO speed no higher than needed (Firmware Notes, MN-35). Slower edges see the
  gaps as even shorter.

## Related
- [[PCB Stack-up]]: the geometry that sets Z0
- [[Differential Pairs]]: impedance between two traces
- [[Series Termination]]: absorbing the reflection at the source
- [[Length Matching]]

## Check yourself
- In one sentence, what is characteristic impedance?
- Name three things that set a trace's Z0.
- Why was a 2.9 mm gap in the reference plane accepted on the N6 board?
- How far does an edge travel in 1 ns on FR-4 with Dk ≈ 4.1?
- Why does a slower GPIO speed setting help signal integrity?

## My notes


## Sources
- MONK-STM32N6 - Scope and Differences v0.11: §5 Layers row, MN-35, MN-41 (citing AN5967 Rev 6 14.4, IPC-2141, ST
  MB1939 sheet 7).
- MONK-STM32N6 - Layout Guide v0.11, checklist row 7; Firmware Notes (fast I/O speed).
- Transmission-line definitions and the one-sixth rule: general practice, not checked against a source.
