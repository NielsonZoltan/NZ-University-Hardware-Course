---
tags: [concept, power, switching]
status: seed
---
# MOSFET Capacitances and Gate Charge

## The idea
A MOSFET has three pins and a capacitance between each pair. The datasheet lists them in three combinations, because
those are what you can measure from outside:

| Datasheet name | What it is | What it sets |
|---|---|---|
| **Ciss**, input capacitance | C_GS + C_GD, seen at the gate | how much charge the gate driver must move |
| **Coss**, output capacitance | C_DS + C_GD, seen across drain–source | energy dumped on every hard turn-on, dead-time transitions |
| **Crss**, reverse transfer (Miller) capacitance | C_GD alone, gate to drain | how hard the drain's voltage swing kicks the gate |

Our carrier FET, **IMZC140R011M2H** (Infineon 1400 V SiC, datasheet Rev 1.00, Table 4 p.4), measured at V_DS = 1000 V:
Ciss **4830 pF**, Coss **168 pF**, Crss **15 pF**.

Ciss is about 29× Coss, but that ratio isn't the useful part. What matters is what each one costs in the circuit.

### Gate side: use gate charge, not Ciss
The quick estimate `Q = Ciss × ΔV` undercounts. 4.83 nF × 18 V = 87 nC, but the datasheet's **total gate charge
Q_G = 130 nC** (0 → 18 V, Table 4 p.5). The missing ~40 nC is the **Miller plateau**: while the drain swings 1000 V,
the gate voltage sits flat and the driver's current goes into charging C_GD through that whole swing (Q_GD = 34 nC).
So for the gate driver, use Q_G:

- **Average gate-drive power:** `P = Q_G × ΔV_GS × f_sw`. At 0/18 V and 20 kHz: 130 nC × 18 V × 20 kHz ≈ 47 mW per
  FET, split between the driver and the gate resistors. (A −5/18 V drive swings more, so a little more.)
- **Peak gate current:** `I_peak ≈ ΔV_GS / (R_G,ext + R_G,int)`. With the datasheet's 2.3 Ω external and the FET's own
  **4.5 Ω internal** gate resistance: 18 V / 6.8 Ω ≈ 2.6 A at the start of each edge. The driver must source that.
- **Switching speed:** the time spent on the Miller plateau is roughly `Q_GD / I_gate`. More gate current = faster
  drain edges = less switching loss, but more dv/dt and ringing.

### Drain side: Coss changes with voltage
Capacitances are **not constant**: they shrink as V_DS rises. 168 pF is the value at 1000 V. Averaged over a
0 → 1000 V swing, the datasheet gives an effective **C_o(tr) = 368 pF** (time-related) and **C_o(er) = 334 pF**
(energy-related), about twice the single-point figure. Use those for timing and energy, not 168 pF.

- **Energy lost at every hard turn-on:** the charge on Coss is dumped through the FET's own channel. **E_oss = 107 µJ**
  at 1000 V. At 20 kHz that alone is about 2 W per FET. (It's already included in the datasheet's E_on.)
- **Dead-time transitions:** during dead time, the load current swings the switch node by charging one FET's Coss and
  discharging the other's. Time ≈ `2 × Q_oss / I_load`, with **Q_oss = 294 nC**. At 20 A: ≈ 29 ns. At 2 A: ≈ 290 ns,
  longer than a typical dead time, so at light load the node hasn't finished swinging when the next FET turns on.

### Crss: the gate kick
A fast drain edge pushes current through C_GD into the gate of the FET that's meant to stay off:
`i = Crss × dv/dt`. At 15 pF × 50 V/ns ≈ 0.75 A. If the gate resistance can't sink that, the gate rises above
threshold (V_GS(th) min 3.5 V at 25 °C, 3.2 V typ hot) and the "off" FET partly turns on: a shoot-through pulse.
That's why SiC gate drives often turn off to a **negative** voltage (Infineon recommends −5…0 V, Table 3) and why low
gate-loop inductance matters.

## Why it matters
- **Gate-driver sizing:** the driver's peak current, its supply's average current, and its supply caps all come from
  Q_G, not Ciss.
- **Switching loss** (Coss energy, plus the Miller-plateau time) sets how hot the FET runs at a given switching frequency.
- **Dead time** has to cover the Coss swing at the lowest load current you care about, not just the gate delays.
- **Parallel parts add capacitance.** An anti-parallel diode adds its own capacitance to Coss (below).

## In our designs
- **MONK-Motor-Carrier:** IMZC140R011M2H, six per inverter, two inverters (Mik 2026-11-24).
- **Anti-parallel SiC Schottky (Mik, via Landon 2026-11-30):** **ASA050V170B5**, 1700 V / 50 A (Luminus, preliminary
  datasheet Rev 00), across each FET "in case we want to push beyond the FET's internal diode". Why:
  - The FET's body diode drops **4.2 V typ at 69.1 A** (Table 6 p.7). The Schottky drops **1.40 V typ at 50 A**, so during
    dead time it takes the current at about a third of the loss.
  - The FET's body diode is rated **108 A continuous at 25 °C case, 59 A at 100 °C** (Table 5 p.6). Mik's note said 30 A;
    that's worth asking about.
  - **Cost:** the Schottky's capacitive charge **Q_C = 360 nC at 1200 V** (more than the FET's own Q_oss of 294 nC at
    1000 V) and **E_C = 151 µJ**. Adding it roughly doubles the switch node's capacitance: more turn-on loss and slower
    dead-time swings. That trade is the real decision.
- Gate drivers: NCV51563 per FET; dead-time resistor RDT sets 10 ns/kΩ (carrier O-02, still open).

## Related
- [[Kelvin Connections]]: keeping the gate loop free of load current (TO-247-4)
- [[Decoupling Capacitors]] (the gate driver's supply caps deliver the Q_G pulses)
- [[Schottky Diode Isolation]] (the same diode physics: low forward drop, no stored charge, but capacitance)
- Motor Control course: Gate Drivers, Dead Time, Switching Loss, Inverter Leg

## Check yourself
- Why is `Q_G = 130 nC` bigger than `Ciss × 18 V = 87 nC`? Where does the extra charge go?
- Gate-drive power at 0/18 V, 50 kHz, for all 12 FETs on the carrier?
- Why use C_o(tr) = 368 pF and not Coss = 168 pF to estimate the dead-time swing?
- At what load current does the switch node take longer than 100 ns to swing (FET only, then FET + Schottky)?
- A drain edge of 80 V/ns on the low-side FET: how much current does Crss push into its gate? What keeps it off?

## My notes


## Sources
- IMZC140R011M2H datasheet, Infineon, Rev 1.00 (2025-06-12): Table 3 p.4 (recommended gate voltages), Table 4 p.4–5
  (Ciss, Coss, Crss, E_oss, Q_oss, C_o(er), C_o(tr), Q_G, Q_GD, R_G,int), Table 5 p.6 and Table 6 p.7 (body diode).
  NZ Datasheets/Discretes.
- ASA050V170B5 preliminary datasheet, Luminus / Analog Power Conversion-Electronics, Rev 00 (Dec 2024), p.2: V_F,
  C, Q_C, E_C. NZ Datasheets/Discretes.
- Landon's Duck.ai Q&A (2026-11-30) on Ciss vs Coss: the starting question. Its `I ≈ C ΔV / t` estimate is corrected
  above (use Q_G; capacitances vary with V_DS).
- Formulas (P = Q_G ΔV f, Miller plateau, dead-time swing) are standard practice (Claude, not checked against a
  specific app note); Infineon's gate-drive application notes cover them for CoolSiC.
