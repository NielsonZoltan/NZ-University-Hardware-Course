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
- **A tree that suits many MCUs:** 3.3 V LDO first; its PG enables the core buck; the buck's PG (open drain) holds the MCU
  in reset until the core is good.
- **Read each MCU's rules before reusing a tree.** Some want a supervisor or a minimum supply slew rate that a regulator's
  soft-start doesn't meet.
- **Example, STM32N6** (AN5967 Rev 6 3.5):
  - Main group first: VDD (3.3 V) and VDDA18AON (1.8 V). **VDDA18AON may lag VDD by ≤ 250 µs at power-up and must
    stay ≤ VDD + 50 mV above 0.6 V.**
  - Auxiliary supplies after PWR_ON. A regulator enabled by PWR_ON needs a **pull-down on EN** so it stays off while
    PWR_ON is undriven.
- **Two regulators, two ways to feed the second one:**
  - *Both from the board input:* with the same fixed-time soft-start (tSTR 500 µs on the TPS745, SBVS326) they rise in
    step. At power-down the 3.3 V one drops out first, so the 1.8 V rail can end up above it.
  - *The second from the first's output:* power-down is in order, but the second starts a soft-start later (~500 µs),
    which breaks a 250 µs limit.
  - Allow for both on a prototype, then **scope both rails on both edges at bring-up** and keep the one that passes.

## Related
- [[LDO vs Buck - Heat and Efficiency]]
- [[Pull-up and Pull-down Resistors]]: the EN pull-down
- [[I-O Voltage Domains|I/O Voltage Domains]]: why a pin must not see a voltage above its own rail
- [[Decoupling Capacitors]]: they set how fast rails ramp

## Check yourself
- What's the difference between a regulator's EN pin and its PG pin?
- Why does a buck enabled by PWR_ON need a pull-down on EN, and not a pull-up?
- Two LDOs share the board input. Why can they pass at power-up but fail at power-down?
- What will you measure at bring-up to choose how to feed the second regulator, and what pass/fail numbers apply?

## My notes


## Sources
- ST AN5967 Rev 6 3.1–3.5; TI TPS745 SBVS326A (second-hand: not re-read for this note).
- Why chips care (internal diodes, unknown states): general practice, not checked against a source.
