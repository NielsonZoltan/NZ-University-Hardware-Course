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
- **MN-41 (rev 1):** "RESET# of both [memories] from NRST through a Schottky D301 with a 10 k pull-up (R303)", copied
  from ST's DK (MB1939 sheet 7 uses a BAT60J, D4). D301 = **BAT54HT1G**, because the DK's BAT60JFILM had 0 stock on
  2026-11-25. "At 0.33 mA its ~0.3 V drop keeps RESET# low."
  - 0.33 mA = 3.3 V / 10 k: the pull-up current when NRST is low, at the 3.3 V supply MN-41 assumed.
  - MN-45 moved the flash and R303 to +1V8_IO. The current is now roughly 1.8 V / 10 k ≈ 0.18 mA (arithmetic, ignoring
    the diode drop), so the drop is a little lower. The flash's V_IL at 1.8 V hasn't been checked in these notes:
    check 002-18216.
- **Rev 0 → rev 1 change** (Rev 1 Memory Options §6): rev 0 tied RESET# straight to NRST. Adopting the diode was a
  deliberate copy of ST's pattern.
- **NRST cap limit** (MN-30): internal resets must pull NRST below V_IL, or "the flash RESET# misses watchdog /
  software resets". The diode adds its drop on top, so NRST must really reach a clean low.
- **Firmware gap** (Firmware Notes): a software reset that doesn't pull NRST leaves the memory in its current mode.
  Suggested (Claude, not verified): issue the flash's software reset before a warm restart.

## Related
- [[Pull-up and Pull-down Resistors]]: the 10 k on RESET#
- [[I-O Voltage Domains|I/O Voltage Domains]]: the pull-up goes to the *flash's* rail
- [[ERC, DRC and Netlist Checks]]: an audit found the reset-cap problem

## Check yourself
- Draw the NRST → RESET# circuit from memory and mark which way the diode points.
- Why a Schottky and not a 1N4148-type diode?
- What goes wrong if a debugger resets the MCU but the flash stays in octal mode?
- Work out the pull-up current when NRST is low with the flash on 1.8 V.
- What must be true of the flash's V_IL for the circuit to work?

## My notes


## Sources
- MONK-STM32N6 - Scope and Differences v0.11: MN-30, MN-41, MN-45.
- MONK-STM32N6 - Rev 1 Memory Options §6 (ST STM32N6570-DK MB1939-N6570-C02 sheet 7).
- MONK-STM32N6 - Firmware Notes (Memory reset / INT row).
- Schottky vs silicon forward drop: general practice, not checked against a source.
