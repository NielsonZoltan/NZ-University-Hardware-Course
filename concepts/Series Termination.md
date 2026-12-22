---
tags: [concept, layout, signal-integrity]
status: seed
---
# Series Termination

## The idea
When a fast edge reaches the end of a trace and meets an input pin (high impedance), it reflects back. If the driver's
output impedance is lower than the trace's Z0, the reflection bounces again at the driver. The result is **ringing**:
overshoot and undershoot on every edge.

**Series termination** is a small resistor in series with the trace, **right at the driver**. Chosen so that driver
impedance + resistor ≈ Z0, it absorbs the reflection when it comes back to the source, so the line settles after one
round trip. (general practice, not checked against a source)

Typical values are 22–33 Ω. Side effects:
- The edge at the receiver gets a little slower (the R and the line's capacitance form a filter). Usually welcome.
- Less overshoot means less stress on input protection and less emission.

It only works at the driver end, and it suits point-to-point lines (one driver, one receiver).

## Why it matters
Clocks are the worst case: a ring on a clock edge can be seen as two edges, double-clocking the logic. One cheap
resistor near the pin fixes it, but only if the footprint is there before the board is made.

## In our designs
- **Octal flash clock on the STM32N6:** DS14791 Rev 11 Table 93 note 3 says the 200 MHz DTR timing figures **assume 33 Ω
  on CLK**. Here the resistor is part of the timing spec, not just damping. It goes at the MCU.
- **Oscillator output:** a 0 Ω series resistor at the oscillator end is a site for 22–33 Ω damping if the input rings.
- **Debug lines on a CTI-20 header:** TDO through 22 Ω near the MCU (its driver), TCK through 22 Ω near the header (the
  probe drives TCK). Each resistor sits at its line's driver.
- **Fewest reels:** keep one damping value, such as 22 Ω, among your standard resistors, so a damping site costs no new
  reel.

## Related
- [[Controlled Impedance]]: the Z0 being matched
- [[Length Matching]]: the clock resistor sits on the matched bus
- [[Shield Can and Boundary Filtering]]: a series R with a cap is a filter, not a termination

## Check yourself
- Why does series termination go at the driver, not the receiver?
- Why does the STM32N6's octal flash clock *need* 33 Ω, beyond just damping?
- On the CTI-20 header, why is TDO's resistor near the MCU but TCK's near the header?
- Why put a 0 Ω footprint in series with an oscillator output?
- What happens to the edge rate at the receiver when you add series R?

## My notes


## Sources
- ST DS14791 Rev 11 Table 93 note 3 (second-hand: not re-read for this note).
- Reflection and source-matching theory: general practice, not checked against a source.
