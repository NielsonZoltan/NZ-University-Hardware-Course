---
tags: [tips]
status: seed
---
# Hardware Tips and Tricks

Short, practical lessons from real boards and from the people who taught them. One line each, with a link to the
full note when there is one. Add the date and who it came from.

## EMC and shielding
- **Shield the noisy core and filter every crossing.** A can over the MCU and its decoupling; incoming signals
  cross on an inner layer and get a series R + C to ground just inside the wall, or the R straddles a notch in the
  wall. Fast signals need other treatment. → [[Shield Can and Boundary Filtering]] (Mik, 2026-11-25)

## Assembly
- **Practise BGAs on daisy-chain dummies first.** Split the balls into interleaved chains with test pads so a meter
  finds shorts as well as opens. → [[Daisy-Chain Test Coupons]] (Landon / Andrew / Claude, 2026-11-25)
- **Measure the profile on a board, not the oven.** Thermocouple on a scrap board; the oven's sensor can be 5–10 °C
  off. Confirm the paste alloy first. → [[Reflow Soldering and Profiles]] (HW-Project-Template LEARNINGS §4)
- **Count reflow cycles.** Buttons and oscillators may allow only 2; a module on a carrier has used both, so no reflow
  rework after. → [[Castellated Modules]] (MONK-F28386D rev 1 lessons, D8)
- **Polarity and rotation are the main assembly risk.** A symmetric SOT-23-6 rotated 180° swaps VCC and GND and the
  vision system can't see it. Dry run without paste; check pin 1 on the first pick. (HW-Project-Template LEARNINGS §4)
- **Check the dielectric of every substitute.** X5R slipped into an X7R-only design on MONK-F28386D rev 1.
  → [[Decoupling Capacitors]] (MONK-F28386D rev 1 lessons, D6)

## Power
- **Count the LDO's heat, not just its current.** Power in an LDO = (V_in − V_out) × I. A 500 mA part in a 2×2 mm
  package can overheat long before 500 mA. → [[LDO vs Buck - Heat and Efficiency]] (MONK-STM32N6 rev 1 +3V3 budget,
  2026-11-25)
- **Keep the reset net's capacitance small.** STM32N6 NRST: ≤ 10 nF total, or internal resets don't reach the flash's
  RESET#. → [[Pull-up and Pull-down Resistors]] (MN-30, 2026-11-24 datasheet audit)
- **Order inner copper weight from the currents.** 0.5 oz inner failed the N6's power nets; order 1 oz.
  → [[Trace Current Capacity]] (MN-34, 2026-11-24)
- **Size a gate driver from Q_G, not Ciss.** Ciss × ΔV misses the Miller plateau: 87 nC vs 130 nC on our SiC FET.
  Coss shrinks with voltage, so use the datasheet's effective C_o(tr) for dead-time swings.
  → [[MOSFET Capacitances and Gate Charge]] (Landon, 2026-11-30)

## Pins and boot
- **Never put a PWM or driver-enable on a pin the boot ROM drives.** The ROM toggles some pins as UART TX during serial
  boot. (MONK-STM32N6 Scope §3; MN-29, 2026-11-24 audit)
- **Check which supply domain a pin lives in.** The N6's OSC_IN is 1.8 V only; the oscillator was first wired to
  3.3 V. → [[I-O Voltage Domains|I/O Voltage Domains]] (MN-20)
- **A voltage-select fuse is permanent.** Never set an HSLV / 1.8 V I/O option on a bank powered at 3.3 V.
  → [[I-O Voltage Domains|I/O Voltage Domains]] (MN-45, RM0486)

## Layout
- **ESD array channels are a placement decision.** Assign channels so each array's pins sit next to each other on the
  connector. → [[ESD and TVS Protection]] (HW-Project-Template LEARNINGS §4)
- **Crosstalk spacing is a post-route study, not a DRC rule.** As live rules they made routing much harder and flooded
  DRC. (Landon, 2026-11-23; MS-08)
- **A stack-up change and its layout guide go in the same commit.** (MONK-F28386D rev 1 lessons, L1)
- **Via current is the hole, not the pad.** The plated barrel carries it; a bigger diameter adds nothing. Bigger hole
  or more vias in parallel. → [[Vias - Plating, Current and Cost]] (2026-12-02)
- **Check the fab's quote form, not its help text, for price thresholds.** JLCPCB's help says 0.2 mm via holes are free
  at ≥ 0.45 mm diameter; the form charged ~$51 for them. → [[Vias - Plating, Current and Cost]] (MS-11)

## Verification
- **ERC 0 isn't "connected as intended".** Diff the netlist against a written plaintext schematic, pin for pin.
  → [[ERC, DRC and Netlist Checks]] (MONK-F28386D rev 1 lessons, P2)
- **Audit against the datasheets before layout, not at release.** The N6's release audit found 4 violations that
  needed layout rework. → [[ERC, DRC and Netlist Checks]] (HW-Project-Template LEARNINGS P16)
