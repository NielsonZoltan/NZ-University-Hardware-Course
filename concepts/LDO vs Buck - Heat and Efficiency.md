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
**Worked example: MONK-STM32N6 rev 1 +3V3 (MN-45c, 2026-11-25).**
- U101 is a TPS745 LDO, 500 mA, 5 V in, 3.3 V out. Its WSON-6 (DRV) package has θJA = 80.3 °C/W (SBVS326A 6.4, as
  quoted in `parts/RECHECK.md` P-01).
- The part search P-01 set a limit: **0.6 W at 85 °C ambient** (judgement: keeps T_J ≤ 125 °C).
- Rev 1 added a 1.8 V-capable octal flash, two USB PHYs and more I/O. Estimated +3V3 load (Claude, estimates):
  ~400 mA typical, ~540 mA worst.
- Worst case: (5.0 − 3.3) V × 0.54 A ≈ **0.92 W**. Over the 0.6 W limit, and over the part's 500 mA rating too.
  T_J ≈ 85 + 0.92 × 80.3 ≈ 159 °C at 85 °C ambient. Too hot.
- Fix: the flash and VDDIO3 moved to a new **+1V8_IO** rail, taken from the 3 A +1V8_SMPS buck through a ferrite
  (FB203). The buck's worst-case load was 757 mA (Scope §10), so it has room, and a buck wastes far less.
- Note the numbers: 40 °C of allowed rise ÷ 80.3 °C/W ≈ 0.5 W. So with the TPS745 alone, 0.6 W at 85 °C is already
  marginal. RECHECK P-01 records that the 85 °C rule was relaxed to lab ambient (Landon 2026-11-24): 0.51 W at 300 mA
  gives T_J ≈ 126 °C at 85 °C, ≈ 66 °C at 25 °C.

**Series choices** (Module Standard 2):
- 3.3 V from an LDO because it's quiet enough for the analog rail. Heat at 5.25 V in: (5.25 − 3.3) × 0.22 A ≈ 0.43 W,
  about 35 °C of rise.
- The core rail from a buck fed from VIN, not from the LDO, "so the core current isn't burnt in the LDO": 0.5 A ×
  2.1 V ≈ 1 W.
- Buck hot loop ≤ 3 mm, switch node short with nothing under it on any layer (Layout Guide 3.1, from TPS62850x
  SLUSEC8C 9.5). LDO thermal pad to GND copper, vias around it, not in it (Layout Guide 3.2).

## Related
- [[Power Sequencing]]: which rail comes up first
- [[Ferrite Beads]]: how +1V8_IO is branched from the buck
- [[Trace Current Capacity]]: the copper that carries the current
- [[Decoupling Capacitors]]
- Lab: [[Lab 2 - LDO Heat and Supply Ripple]]
- Motor course: Thermal Resistance, Package-Limited Power (same T = P × θ idea for FETs)

## Check yourself
- An LDO makes 3.3 V from 5 V at 200 mA. How many watts does it burn? What efficiency is that?
- Same output from a 90 % efficient buck: how many watts lost?
- With θJA = 80 °C/W and T_J max 125 °C, what's the most an LDO may dissipate at 85 °C ambient? At 25 °C?
- Why does the MONK series keep the 3.3 V rail on an LDO at all?
- Name two things you must lay out carefully around a buck that an LDO doesn't need.

## My notes


## Sources
- MONK-STM32N6 - Scope and Differences v0.11: MN-45c (+3V3 budget), §10 (regulators, U4 buck 757 mA worst case).
- MONK-STM32N6 `hardware/monk/parts/RECHECK.md` P-01 (TPS745 DRV θJA 80.3 °C/W, SBVS326A 6.4; 0.6 W at 85 °C
  criterion, relaxed 2026-11-24) and `parts/P-01_ldo_3v3_results.md`.
- MONK Series - Module Standard v0.2, Section 2.
- MONK-STM32N6 - Layout Guide v0.11, Sections 3.1 and 3.2.
- Buck efficiency range: general practice, not checked against a source.
