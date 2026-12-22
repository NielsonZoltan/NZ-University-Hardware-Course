---
tags: [concept, power, thermal]
status: seed
---
# LDO vs Buck - Heat and Efficiency

## The idea
Two common ways to make a lower voltage from a higher one:

- **LDO** (low-dropout linear regulator): a transistor that acts like a variable resistor. It drops the extra voltage
  across itself and turns it into heat. The input current is the output current plus a small **ground current** I_GND that
  runs the LDO itself, so:

  $$P_{\text{LDO}} = (V_{in} - V_{out}) \times I_{out} + V_{in} \times I_{GND} \approx (V_{in} - V_{out}) \times I_{out}$$

  The short form is fine when I_GND is tiny next to I_out. Check it at light load.

  It's quiet (no switching), small and cheap. It's inefficient when V_in is far above V_out.
- **Buck** (step-down switching regulator): a switch chops the input on and off fast, and an inductor and capacitor
  smooth it. It trades voltage for current, so the input current is *less* than the output current. Typical
  efficiency is 80–95 % (general practice, not checked against a source):

  $$P_{in} = \frac{P_{out}}{\eta}, \qquad P_{\text{loss}} = P_{in} - P_{out}$$

  It makes switching noise, and needs an inductor and careful layout of its **hot loop** (input cap → switch → ground
  → input cap, where the fast current pulses flow).

The heat turns into a temperature rise through the package's **thermal resistance** θJA (°C per watt, from junction to
ambient air):

$$T_J = T_A + P \times \theta_{JA}$$

The junction must stay below its limit (often 125 °C).

## Why it matters
An LDO's **current rating isn't its real limit**. A 500 mA LDO in a 2 × 2 mm package can overheat at 300 mA if the
voltage drop is large. Always check watts, then temperature.

## In our designs
**Worked example: a 500 mA LDO, 5 V in, 3.3 V out**, in a 2 × 2 mm package with θJA = 80 °C/W (the TPS745 in WSON-6 is
80.3, SBVS326A 6.4).
- At the full 0.5 A: (5.0 − 3.3) V × 0.5 A = **0.85 W**. At 85 °C ambient, T_J ≈ 85 + 0.85 × 80 ≈ **153 °C**. Too hot,
  although the current is within the rating.
- What it can really do: 40 °C of allowed rise ÷ 80 °C/W = **0.5 W**, so about 0.29 A at 85 °C ambient.
- Fix: move a load that can run at 1.8 V onto a buck with current to spare, through a ferrite if it needs a cleaner rail
  ([[Ferrite Beads]]). A buck wastes far less.
- Do this budget again whenever a part is added. Loads creep up between revisions.

**Choices we make:**
- 3.3 V from an LDO when the load is small and the rail also feeds analog, because it's quiet.
- The core rail from a buck fed from the board's input, not from the LDO, so the core current isn't burnt in the LDO.
- Buck hot loop ≤ 3 mm, switch node short with nothing under it on any layer (from TPS62850x SLUSEC8C 9.5). LDO thermal
  pad to GND copper, vias around it, not in it.

## Related
- [[Power Sequencing]]: which rail comes up first
- [[Ferrite Beads]]: how a quiet rail is branched from a buck
- [[Trace Current Capacity]]: the copper that carries the current
- [[Decoupling Capacitors]]
- Lab: [[Lab 2 - LDO Heat and Supply Ripple]]
- Motor course: Thermal Resistance, Package-Limited Power (same T = P × θ idea for FETs)

## Check yourself
- An LDO makes 3.3 V from 5 V at 200 mA. How many watts does it burn? What efficiency is that?
- Same output from a 90 % efficient buck: how many watts lost?
- With θJA = 80 °C/W and T_J max 125 °C, what's the most an LDO may dissipate at 85 °C ambient? At 25 °C?
- When is an LDO still the right choice for a 3.3 V rail?
- Name two things you must lay out carefully around a buck that an LDO doesn't need.

## My notes


## Sources
- TI TPS745 SBVS326A 6.4 (θJA); TI TPS62850x SLUSEC8C 9.5 (buck layout).
- Buck efficiency range: general practice, not checked against a source.
