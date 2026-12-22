---
tags: [map]
---
# Hardware - Map

The path through the material, in learning order. Each section builds on the one before. Examples come from
real boards, made general, and from public datasheets.

## 0. Practical tips
- [[Hardware Tips and Tricks]]: short lessons, one line each. Read now, re-read after each section.

## 1. Power
Getting clean, correct supplies to the chip.
1. [[Decoupling Capacitors]]: local charge at every supply pin
2. [[LDO vs Buck - Heat and Efficiency]]: (V_in − V_out) × I, and an LDO's heat worked through
3. [[Power Sequencing]]: which rail first, and by how much
4. [[Ferrite Beads]]: quiet branches off a noisy rail
5. [[I-O Voltage Domains|I/O Voltage Domains]]: 1.8 V vs 3.3 V banks, fuses, level shifting
6. [[Pull-up and Pull-down Resistors]]: safe defaults, open drain, reset
7. [[Schottky Diode Isolation]]: one-way reset from NRST to the flash
8. [[ESD and TVS Protection]]: where a person or cable can touch
9. [[Trace Current Capacity]]: IPC-2221B vs IPC-2152, IR drop
10. [[MOSFETs as Power Switches]]: body diode, back-powering, inrush, current limit, load switch vs e-fuse vs mux
11. [[MOSFET Capacitances and Gate Charge]]: Ciss / Coss / Crss, gate charge, anti-parallel diodes
12. [[Kelvin Connections]]: Kelvin source, 4-wire shunt sensing, single-point ground join

Lab: [[Lab 2 - LDO Heat and Supply Ripple]]

## 2. Layout and signal integrity
Turning the schematic into copper that works at speed.
1. [[PCB Stack-up]]: what each layer carries
2. [[BGA Fan-out and Escape Routing]]: dog-bones and the one-trace-per-gap budget
3. [[Vias - Plating, Current and Cost]]: drill then plate, the barrel carries the current, hole-size pricing
4. [[Controlled Impedance]]: when a trace becomes a transmission line
5. [[Differential Pairs]]: USB at 90 Ω
6. [[Length Matching]]: an octal flash's 1.27 mm rule
7. [[Series Termination]]: the 33 Ω on the flash clock
8. [[Castellated Modules]]: a module's soldered edge
9. [[Shield Can and Boundary Filtering]]: EMC at the module level

## 3. Assembly
Building BGA boards in-house.
1. [[Solder Paste and Stencils]]: SAC305, Type 4, area ratio
2. [[Reflow Soldering and Profiles]]: the profile, the second reflow
3. [[Moisture Sensitivity Level]]: bake before reflow

Lab: [[Lab 1 - BGA Reflow on Daisy-Chain Dummies]]

## 4. Verification
Proving the design and the build before trusting them.
1. [[ERC, DRC and Netlist Checks]]: ERC 0 isn't "connected as intended"
2. [[Daisy-Chain Test Coupons]]: opens vs shorts without X-ray

## Elective

- [[Elective - Shenzhen Sourcing and Supplier Mandarin]] — quote a small BOM, review a substitution, and plan sample inspection.

See also: [[Sources and Reading]], [[Interactive Pages]], [SKILLS_CHECKLIST](SKILLS_CHECKLIST.md),
[labs](labs/README.md), [flashcards](flashcards/README.md).
