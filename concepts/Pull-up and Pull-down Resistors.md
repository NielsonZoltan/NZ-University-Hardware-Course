---
tags: [concept, signals, schematic]
status: seed
---
# Pull-up and Pull-down Resistors

## The idea
A pin that nothing drives is **floating**: it picks up noise and reads 0 or 1 at random. A **pull-up** resistor ties the
net weakly to the supply, so it reads 1 unless something actively pulls it low. A **pull-down** ties it weakly to
ground, so it reads 0 by default. "Weakly" means the resistor is large enough (often 10 kΩ) that a real driver easily
overpowers it.

Common jobs:
- **Safe default while a chip is in reset.** MCU pins float during reset and boot. A pull-up on a memory's chip select
  (**CS#**, the `#` means active-low) keeps the memory deselected. A pull-down on a regulator's enable keeps it off.
- **Open-drain outputs.** An **open-drain** output can only pull low; it never drives high. The pull-up makes the
  high. Several open-drain outputs can share one wire: any one of them can pull it low (**wired-OR of active-low assertions**). Interrupt lines
  (INT#), I2C, and reset lines work this way.
- **Strap pins.** Boot-mode pins are read at reset; the pull sets the default mode.

Choosing the value (general practice, not checked against a source):
- Smaller R → faster rising edge (the rise time is about R × C of the net) but more current when the line is low
  (I = V / R).
- Larger R → less current, slower edges, more noise pickup.
- The datasheet often gives a range. Use it.

## Why it matters
Most "the board sometimes doesn't boot" problems come from a pin with no defined state during power-up.

## In our designs
- **Octal flash**, as on ST's STM32N6570-DK (MB1939 sheet 7):
  - **CS# pull-up, 10 k:** keeps the flash deselected while the MCU pins float at reset.
  - **INT# pull-up:** INT# is open drain; the Infineon S28HS datasheet asks 5–10 k (002-18216 Table 7).
  - **RESET# pull-up, 10 k**, with a diode from NRST: see [[Schottky Diode Isolation]].
- **Boot pins:** pull-downs on both, so the default is flash boot. Keep a pin that selects a development mode off the
  board's connectors, so nothing outside can select it.
- **Regulator enable:** pull-down on EN, so it stays off while its driver is undriven.
- **Reset as wired-OR:** a regulator's PG, the button, the probe and the MCU's own reset output all pull the reset net low
  through open-drain outputs.
- **Reset net capacitance limit:** on the STM32N6, C_EXT ≤ 10 nF (DS14791 Rev 11 Table 72), or internal resets may not
  pull NRST low enough, and a flash on the same net would miss watchdog resets. The usual 100 nF is ten times too much;
  use about 2.2 nF. Anything else on the net, such as a probe, counts toward the 10 nF.
- **Our default:** 10 k unless a datasheet limit says otherwise (fewest reels). Example of a limit: the C2000's TRSTn
  pull-down must be ≤ 2.2 k.

## Related
- [[Schottky Diode Isolation]]
- [[Power Sequencing]]: enables held off until their turn
- [[I-O Voltage Domains|I/O Voltage Domains]]: pull to the bank's own rail

## Check yourself
- What does an open-drain output need to make a logic high?
- Why does the flash's CS# get a pull-*up*, and the buck's EN a pull-*down*?
- A 10 k pull-up on a 3.3 V line: how much current flows when the line is held low?
- Why is a 100 nF cap on NRST a problem on the STM32N6?
- Why may several chips share one INT# or reset wire?

## My notes


## Sources
- ST DS14791 Rev 11 Table 72; ST MB1939 sheet 7; Infineon 002-18216 Table 7 (second-hand: not re-read for this note).
- Value trade-off (R × C rise time, I = V/R): general practice, not checked against a source.
