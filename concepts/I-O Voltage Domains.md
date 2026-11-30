---
tags: [concept, power, signals]
status: seed
---
# I/O Voltage Domains

## The idea
A big MCU doesn't run all its pins from one supply. The pins are grouped in **banks**, and each bank has its own supply
pin, often named VDDIOx. That supply sets the bank's **logic level**: a "1" is close to VDDIOx, a "0" close to ground.
So one chip can talk 3.3 V on some pins and 1.8 V on others.

Rules that follow:
- **A pin's input must stay within its bank's limits.** The datasheet's **absolute maximum** (the voltage that may
  damage the part) for a 1.8 V bank is often around 2 V. Feeding 3.3 V into it forces current through the pin's
  protection diodes into the supply.
- **Two parts on one bus must share a level,** or a **level shifter** (a small chip that translates between two
  voltages) sits between them.
- Some chips need to be *told* which voltage a bank runs at (a fuse or register), because the I/O cells work
  differently at 1.8 V. Telling it wrong can damage the chip.

## Why it matters
Lower voltage swings switch faster and use less power, so fast memory buses often run at 1.8 V. But every pin on that
bank then becomes 1.8 V too, including ones that reach the outside world.

## In our designs
- **MN-08 (rev 0):** all I/O supplies at 3.3 V, so carrier logic levels were unchanged. Module Standard 4.5 /
  Scope 4.5: "Never set the HSLV option bits for a 3.3 V domain: they set I/O cells for 1.8 V."
- **MN-45 (rev 1, Mik: "1.8 V if we can"):** VDDIO3 and the octal flash go to 1.8 V to reach 200 MHz DDR.
  - Needs the **HSLV_VDDIO3 fuse** (OTP124 bit 15, RM0486 Rev 4 p.245; permanent) and PWR_SVMCR3.VDDIO3VRSEL = 1.
  - **Setting VRSEL with VDDIO3 at 3.3 V damages the device** (RM0486 p.395). Rev 0 boards are 3.3 V: never there.
  - Before the fuse is set the pins work in **degraded mode**: the boot ROM's slow reads still work.
  - Firmware Notes: programming the fuse is a production step, once per board.
- **Every PN pin becomes 1.8 V.** Pad 23 SPI_nCS is now 1.8 V logic; the carrier level-shifts if needed (MN-45).
  Pad 56 reaches PN7 only through a DNP resistor, because PN7's input max is 1.98 V with VRSEL = 1 (DS14791 Rev 11
  p.139; MN-45b).
- **Other 1.8 V-only inputs on the N6:**
  - OSC_IN is in the VDDA18AON domain: "1.8 V only" (DS14791 Rev 11 Table 48). The oscillator was first on +3V3,
    which would have driven 3.3 V into it; MN-20 moved it to +1V8_AON.
  - The ADC is 1.8 V only (AN5967 3.2). The carrier divides 3.0 V signals to 1.5 V (MN-04b). An N6 on an F28-built
    carrier sees 3.0 V on its ADC pins: "above VDDA18ADC, so current flows into the pin protection".

## Related
- [[Ferrite Beads]]: where the 1.8 V I/O rail comes from
- [[Power Sequencing]]: a pin mustn't see voltage before its own rail is up
- [[Pull-up and Pull-down Resistors]]: pull to the right rail
- [[Series Termination]]: the 33 Ω that the 200 MHz timing assumes

## Check yourself
- What sets a pin's logic-high voltage on a multi-bank MCU?
- Why did moving the flash to 1.8 V change pad 23 on the carrier?
- What happens physically when 3.3 V drives a 1.8 V input pin?
- Why is VRSEL dangerous on a rev 0 board?
- Name two ways to connect a 3.3 V device to a 1.8 V pin safely.

## My notes


## Sources
- MONK-STM32N6 - Scope and Differences v0.11: §4.1, §4.5, MN-04b, MN-08, MN-20, MN-45, MN-45b (citing DS14791 Rev 11
  Table 48 and p.139, RM0486 Rev 4 p.245 and p.395, AN5967 Rev 6 3.2).
- MONK-STM32N6 - Firmware Notes (VDDIO3 1.8 V row).
- MONK-STM32N6 - Rev 1 Memory Options §1.
- Protection-diode current and level-shifter idea: general practice, not checked against a source.
