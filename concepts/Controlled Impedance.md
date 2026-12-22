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

**Speed:** signals in stripline travel at about c / √Dk. For Dk ≈ 4.1 that's ≈ 15 cm per ns. For microstrip, use
the effective Dk for the geometry because some of the electric field is outside the laminate.

**When does it matter?** A common rule: if the trace is shorter than about a sixth of the distance the edge travels
during its rise time, reflections settle before they matter. (general practice, not checked against a source)

## Why it matters
- A mismatch (a gap in the plane, a change of width, a stub) reflects part of the edge back: ringing, false clocking,
  extra emissions.
- Fabs sell a tested impedance service (they measure coupons and adjust). It costs extra.

## In our designs
- **Target:** ST's STM32N6 hardware guide (AN5967 Rev 7 §14.4.3) gives **50 Ω single-ended** and **100 Ω differential**
  for XSPI. It recommends short runs and avoiding vias and clock meanders. ST's dev kit targets 45–55 Ω for its octal
  flash (MB1939 sheet 7).
- **Impedance by width, no paid service.** On short runs we compute the width from the fab's published stack-up
  (asymmetric stripline, IPC-2141) and don't buy the tested ±10 %.
- **Look for reference gaps.** A via field punches holes in the planes, and Z0 rises over each hole. Compare the gap with
  the edge: a 1 ns edge spans about 15 cm, so a 3 mm gap is electrically short. Check it with a script, not by eye.
- **Firmware link:** set fast-bus GPIO speed no higher than needed. Slower edges see the gaps as even shorter.

## Related
- [[PCB Stack-up]]: the geometry that sets Z0
- [[Differential Pairs]]: impedance between two traces
- [[Series Termination]]: absorbing the reflection at the source
- [[Length Matching]]

## Check yourself
- In one sentence, what is characteristic impedance?
- Name three things that set a trace's Z0.
- Why can a 3 mm gap in the reference plane be acceptable with 1 ns edges?
- How far does an edge travel in 1 ns on FR-4 with Dk ≈ 4.1?
- Why does a slower GPIO speed setting help signal integrity?

## My notes


## Sources
- [ST AN5967 Rev 7, §14.4.3](https://www.st.com/resource/en/application_note/an5967-getting-started-with-hardware-development-for-stm32n6-mcus-stmicroelectronics.pdf); ST MB1939 sheet 7; IPC-2141.
- [TI AN-905, Propagation Velocity and Intrinsic Delay](https://www.ti.com/lit/an/snla035/snla035.pdf).
- Transmission-line definitions and the one-sixth rule: general practice, not checked against a source.
