---
tags: [concept, power, layout, sensing]
status: seed
---
# Kelvin Connections

## The idea
A **Kelvin connection** is a separate wire joined *right at a device's pin* that carries (almost) no current. It is used
only to sense a voltage or to return a small signal, while the big current takes its own path. The voltage drop and the
inductive kick of the power path then stay out of the small signal's loop.

The name comes from Kelvin's **4-wire resistance measurement**: two wires push a current through the part, two other
wires measure the voltage across it. No current flows in the measuring wires, so their resistance adds no error.

Two effects make a shared path bad:
- **Resistive drop:** V = I·R. 50 A through 0.1 mΩ of copper is 5 mV, as big as a shunt signal.
- **Inductive drop:** V = L·di/dt. A SiC FET switching 50 A in 20 ns is 2.5 A/ns; 5 nH of source lead gives
  **12.5 V**.

## Why it matters
**1. Gate drive (Kelvin source).** In a 3-pin package the gate driver's return shares the source lead with the load
current. During switching, L·di/dt across that lead *subtracts* from the gate voltage: switching slows, rings, and the
FET can even turn itself back on. A **4-pin package** (TO-247-4) adds a **Kelvin source** pin, a second source bond that
carries only gate current. Route the driver's return to it, and the gate loop (driver → gate → Kelvin source → driver)
never carries load current.

**2. Shunt current sensing.** Take the sense pair from the shunt's own inner pads (or use a 4-terminal shunt), route the
two lines as a tight pair to the ADC / modulator, and never let them share copper with the power path. Otherwise the
copper's drop is measured as current.

**3. Single-point ground join.** The sense / signal ground meets the power ground at **one** point (often at the shunt's
low side), so power return current doesn't flow through the sense ground and shift its reference.

## In our designs
- **MONK Motor Carrier, O-13** (Mik, 2026-12-03, all three): gate-drive returns to the Kelvin-source pin of the
  IMZC140R011M2H (Infineon CoolSiC, TO-247-4); Kelvin sensing on the inverter shunts into the sigma-delta modulators;
  a single-point join of sense ground to power ground. Layout rules to be written when the power stage is placed.
- Same idea at a smaller scale on the MONK module: the buck's feedback divider is taken from the output capacitor, not
  from the middle of the power trace.

## Related
- [[MOSFET Capacitances and Gate Charge]]: the gate loop that the Kelvin source keeps clean
- [[Trace Current Capacity]]: the I·R drop in copper
- [[Shield Can and Boundary Filtering]]: keeping return currents out of quiet references

## Check yourself
- Why does the same SiC die switch faster in TO-247-4 than in TO-247-3 with the same gate driver?
- Work it out: 40 A switched in 25 ns through 4 nH of shared source lead. How many volts fight the gate?
- On a shunt, which pads do the sense lines come from, and why not from the power traces?
- Where should the sense ground join the power ground, and what goes wrong with two joins?

## My notes


## Sources
- Infineon IMZC140R011M2H datasheet: TO-247-4 package with a separate Kelvin source pin (pin assignment in the
  datasheet's package section).
- General principle: four-terminal (Kelvin) sensing; L·di/dt numbers above are illustrative (Suggested, Claude,
  2026-12-03), not measured on our hardware.
- MONK Motor Carrier Scope and Decisions, O-13 (2026-12-03).
