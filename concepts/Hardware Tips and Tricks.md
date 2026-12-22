---
tags: [tips]
status: seed
---
# Hardware Tips and Tricks

Short, practical lessons from real boards. One line each, with a link to the
full note when there is one.

## EMC and shielding
- **Shield the noisy core and filter every crossing.** A can over the MCU and its decoupling; incoming signals
  cross on an inner layer and get a series R + C to ground just inside the wall, or the R straddles a notch in the
  wall. Fast signals need other treatment. → [[Shield Can and Boundary Filtering]]

## Assembly
- **Practise BGAs on daisy-chain dummies first.** Split the balls into interleaved chains with test pads so a meter
  finds shorts as well as opens. → [[Daisy-Chain Test Coupons]]
- **Measure the profile on a board, not the oven.** Thermocouple on a scrap board; the oven's sensor can be 5–10 °C
  off. Confirm the paste alloy first. → [[Reflow Soldering and Profiles]] (HW-Project-Template LEARNINGS §4)
- **Count reflow cycles.** Buttons and oscillators may allow only 2; a module on a carrier has used both, so no reflow
  rework after. → [[Castellated Modules]]
- **Polarity and rotation are the main assembly risk.** A symmetric SOT-23-6 rotated 180° swaps VCC and GND and the
  vision system can't see it. Dry run without paste; check pin 1 on the first pick. (HW-Project-Template LEARNINGS §4)
- **Check the dielectric of every substitute.** X5R slips into X7R-only designs as a substitute.
  → [[Decoupling Capacitors]]

## Power
- **An off MOSFET still conducts one way.** Its body diode can feed power back into a dead supply. Draw the diode in before
  trusting the switch. → [[MOSFETs as Power Switches]]
- **Count the LDO's heat, not just its current.** Power in an LDO ≈ (V_in − V_out) × I. A 500 mA part in a 2×2 mm
  package can overheat long before 500 mA. → [[LDO vs Buck - Heat and Efficiency]]
- **Keep the reset net's capacitance small.** STM32N6 NRST: ≤ 10 nF total, or internal resets don't reach the flash's
  RESET#. → [[Pull-up and Pull-down Resistors]] (DS14791 Table 72)
- **Order inner copper weight from the currents.** Power nets that pass at 1 oz can fail at 0.5 oz.
  → [[Trace Current Capacity]]
- **Size a gate driver from Q_G, not Ciss.** Ciss × ΔV misses the Miller plateau: 87 nC vs 130 nC on a 1400 V SiC FET.
  Coss shrinks with voltage, so use the datasheet's effective C_o(tr) for dead-time swings.
  → [[MOSFET Capacitances and Gate Charge]]

## Pins and boot
- **Never put a PWM or driver-enable on a pin the boot ROM drives.** The ROM toggles some pins as UART TX during serial
  boot.
- **Check which supply domain a pin lives in.** The STM32N6's OSC_IN is 1.8 V only, even with 3.3 V
  I/O banks. → [[I-O Voltage Domains|I/O Voltage Domains]]
- **A voltage-select fuse is permanent.** Never set an HSLV / 1.8 V I/O option on a bank powered at 3.3 V.
  → [[I-O Voltage Domains|I/O Voltage Domains]] (RM0486)

## Layout
- **ESD array channels are a placement decision.** Assign channels so each array's pins sit next to each other on the
  connector. → [[ESD and TVS Protection]] (HW-Project-Template LEARNINGS §4)
- **Crosstalk spacing is a post-route study, not a DRC rule.** As live rules they made routing much harder and flooded
  DRC.
- **A stack-up change and its layout guide go in the same commit.**
- **Via current is the hole, not the pad.** The plated barrel carries it; a bigger diameter adds nothing. Bigger hole
  or more vias in parallel. → [[Vias - Plating, Current and Cost]] (2026-12-02)
- **Check the fab's quote form, not its help text, for price thresholds.** JLCPCB's help says 0.2 mm via holes are free
  at ≥ 0.45 mm diameter; the form added a fee for them. → [[Vias - Plating, Current and Cost]]

## Verification
- **ERC 0 isn't "connected as intended".** Diff the netlist against a written plaintext schematic, pin for pin.
  → [[ERC, DRC and Netlist Checks]]
- **Audit against the datasheets before layout, not at release.** A violation found at release means
  layout rework. → [[ERC, DRC and Netlist Checks]] (HW-Project-Template LEARNINGS P16)
