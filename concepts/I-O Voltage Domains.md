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
The STM32N6 is a good example, because ST writes the rules down:
- **All banks at 3.3 V** is the simple choice. Then never set the high-speed low-voltage (HSLV) options: they set the I/O
  cells for 1.8 V.
- **A bank at 1.8 V** lets an octal flash reach 200 MHz DDR.
  - It needs a **permanent fuse** (HSLV_VDDIO3, OTP124 bit 15, RM0486 Rev 4 p.245) and PWR_SVMCR3.VDDIO3VRSEL = 1.
  - **Setting VRSEL with the bank at 3.3 V damages the device** (RM0486 p.395).
  - Before the fuse is set the pins work in a **degraded mode**, fast enough for the boot ROM's slow reads.
  - Programming a fuse is a production step, once per board. Plan for it.
- **The whole bank moves.** Other signals on that bank become 1.8 V too, so check each one that leaves the board. With
  VRSEL = 1 the input maximum is 1.98 V (DS14791 Rev 11 p.139).
- **Some inputs are 1.8 V only** whatever the banks run at: OSC_IN (DS14791 Rev 11 Table 48) and the ADC (AN5967 3.2). A
  3.3 V oscillator or a 3 V sensor needs a different supply or a divider.

## Related
- [[Ferrite Beads]]: where the 1.8 V I/O rail comes from
- [[Power Sequencing]]: a pin mustn't see voltage before its own rail is up
- [[Pull-up and Pull-down Resistors]]: pull to the right rail
- [[Series Termination]]: the 33 Ω that the 200 MHz timing assumes

## Check yourself
- What sets a pin's logic-high voltage on a multi-bank MCU?
- A flash moves to 1.8 V. Why might an unrelated SPI chip select change level too?
- What happens physically when 3.3 V drives a 1.8 V input pin?
- Why is VRSEL dangerous on a board whose bank runs at 3.3 V?
- Name two ways to connect a 3.3 V device to a 1.8 V pin safely.

## My notes


## Sources
- ST DS14791 Rev 11 Table 48 and p.139; RM0486 Rev 4 p.245 and p.395; AN5967 Rev 6 3.2 (second-hand: not re-read for this note).
- Protection-diode current and level-shifter idea: general practice, not checked against a source.
