---
tags: [concept, power]
status: seed
---
# Power Sequencing

## The idea
A modern MCU has several supply rails (I/O, core, analog, always-on). **Power sequencing** is the order and timing in
which those rails come up at power-on and go down at power-off. The datasheet or hardware app note states the rules,
for example "rail B may lag rail A by at most X µs" or "rail B must never be above rail A".

Why chips care: inside, the rails are joined by protection diodes and level shifters. If one rail is up and another is
down, current can flow through paths that were never meant to carry it, or logic can start in an unknown state.
(general practice, not checked against a source)

Ways to control the order:
- **Enable chaining:** regulator A's **power-good** (PG, an output that goes high when its rail is in range) drives
  regulator B's **enable** (EN) pin.
- **Same source, same soft-start:** two regulators that start together and ramp at a fixed rate stay in step.
- **MCU-controlled:** the MCU itself switches on a later rail (the STM32N6's PWR_ON pin).
- **Reset held** until every rail is good, by a supervisor or a PG line into reset.

## Why it matters
Sequencing faults are hard to find. The board may work on the bench and fail cold, or fail one power-up in a hundred.
Power-down matters as much as power-up: as the input sags, regulators drop out in some order you didn't choose.

## In our designs
- **MONK series tree** (Module Standard 2): 3.3 V LDO first; its PG enables the core buck; the buck's PG (open drain)
  holds the MCU in reset until the core is good. "Every MCU in the series so far wants that order."
- **MS-01 (series rule):** read each MCU's power-up/down and reset rules before reusing the tree. MONK-F28386D rev 1
  accepted a deviation: the F2838x wants a supervisor or minimum supply slew rates that the soft-starts don't meet
  (Module Standard 2.1; Lessons D1).
- **MONK-STM32N6** (Scope §10, citing AN5967 Rev 6 3.5):
  - Main group first: VDD (+3V3) and VDDA18AON (+1V8_AON). **VDDA18AON may lag VDD by ≤ 250 µs at power-up and must
    stay ≤ VDD + 50 mV above 0.6 V.**
  - Both are TPS745 LDOs from VIN with EN tied to VIN, so they start together. The TPS745 soft-start is a fixed-time
    ramp (tSTR 500 µs, SBVS326), so the 1.8 V rail stays below the 3.3 V rail on the way up.
  - Auxiliary group after PWR_ON: the +1V8_SMPS buck's EN = PWR_ON, with a **100 k pull-down on EN** so the buck stays
    off while PWR_ON is undriven.
  - Power-down risk: as VIN collapses, U2 drops out before U3, so VDDA18AON could exceed VDD by more than 50 mV.
- **MN-33: a jumper choice, settled at bring-up.** U102's input comes from VIN (R110 fitted) or from +3V3 (R111, DNP).
  From VIN: power-up OK, power-down violates. From +3V3: power-down OK, but U102 starts after U101 (~500 µs), likely
  more than 250 µs. An EN divider was rejected: the TPS745's EN thresholds (0.3 V low / 1.0 V high) are too wide.
  **Bring-up: scope +3V3 and +1V8_AON on both edges, fit the better jumper.**
- **+1V8_IO** (MN-45c) comes from the buck, which runs with PWR_ON and comes up after VDD (AN5967 Rev 6 3.1–3.2).

## Related
- [[LDO vs Buck - Heat and Efficiency]]
- [[Pull-up and Pull-down Resistors]]: the 100 k EN pull-down
- [[I-O Voltage Domains|I/O Voltage Domains]]: why a pin must not see a voltage above its own rail
- [[Decoupling Capacitors]]: they set how fast rails ramp

## Check yourself
- What's the difference between a regulator's EN pin and its PG pin?
- Why does the +1V8_SMPS buck need a pull-down on EN, and not a pull-up?
- In MN-33, why does feeding U102 from VIN pass at power-up but fail at power-down?
- What will you measure at bring-up to choose between R110 and R111, and what pass/fail numbers apply?

## My notes


## Sources
- MONK Series - Module Standard v0.2, Sections 2 and 2.1 (MS-01).
- MONK Series - Lessons from MONK-F28386D Rev 1, D1.
- MONK-STM32N6 - Scope and Differences v0.11: §10 (Sequencing), MN-33, MN-45c (citing AN5967 Rev 6 3.1–3.5 and
  TPS745 SBVS326A).
- Why chips care (internal diodes, unknown states): general practice, not checked against a source.
