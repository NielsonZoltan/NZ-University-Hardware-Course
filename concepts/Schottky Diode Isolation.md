---
tags: [concept, signals, schematic]
status: seed
---
# Schottky Diode Isolation

## The idea
Sometimes one signal should drive another **in one direction only**. A diode does that: current flows from anode to
cathode, not back.

Example: the MCU's reset line (NRST) should also reset the external flash, but nothing on the flash side should ever be
able to pull the MCU into reset. So:

```
            +V (flash supply)
               │
             [10 k]  pull-up
               │
NRST ──|<──────┴──── flash RESET#
      diode (cathode to NRST)
```

- NRST goes low → the diode conducts → RESET# is pulled down to about one diode drop above 0 V. The flash resets.
- NRST high → the diode is off, the pull-up holds RESET# high.
- Anything pulling RESET# low can't pull NRST low: the diode blocks it.

A **Schottky diode** is used because its forward drop is small (around 0.3 V at low current, against ~0.7 V for a
normal silicon diode; general practice, not checked against a source). The "low" that reaches RESET# is NRST's low plus
that drop, so it has to stay below the flash's input-low threshold (V_IL).

## Why it matters
- Without the reset link, a debugger reset or a watchdog reset restarts the MCU but leaves the flash in whatever mode
  firmware put it in (octal, 4-byte addresses). The boot ROM then can't read it and the board won't boot until a power
  cycle.
- A direct wire works too, but then the flash side (or its pull-up network) becomes part of the MCU's reset net.

## In our designs
- **ST's dev kit does this** for its external memories (MB1939 sheet 7, a BAT60J with a 10 k pull-up). A **BAT54HT1G** is
  an easy substitute. We use the same pattern.
  - Pull-up current when NRST is low: 3.3 V / 10 k = 0.33 mA, where the diode drops about 0.3 V. With the flash on 1.8 V
    it's roughly 0.18 mA, and the drop is a little lower.
  - Check the flash's V_IL at the voltage it runs at. At 1.8 V there's less room.
- **NRST capacitance limit:** internal resets must pull NRST below V_IL, or the flash misses watchdog and software resets
  ([[Pull-up and Pull-down Resistors]]). The diode adds its drop on top, so NRST must reach a clean low.
- **Firmware gap:** a software reset that doesn't pull NRST leaves the memory in its current mode. Suggested (not
  verified): issue the flash's software reset before a warm restart.

## Related
- [[Pull-up and Pull-down Resistors]]: the 10 k on RESET#
- [[I-O Voltage Domains|I/O Voltage Domains]]: the pull-up goes to the *flash's* rail
- [[ERC, DRC and Netlist Checks]]: a datasheet audit catches a reset cap that's too big

## Check yourself
- Draw the NRST → RESET# circuit from memory and mark which way the diode points.
- Why a Schottky and not a 1N4148-type diode?
- What goes wrong if a debugger resets the MCU but the flash stays in octal mode?
- Work out the pull-up current when NRST is low with the flash on 1.8 V.
- What must be true of the flash's V_IL for the circuit to work?

## My notes


## Sources
- ST STM32N6570-DK schematic MB1939-N6570-C02 sheet 7 (second-hand: not re-read for this note).
- Schottky vs silicon forward drop: general practice, not checked against a source.
