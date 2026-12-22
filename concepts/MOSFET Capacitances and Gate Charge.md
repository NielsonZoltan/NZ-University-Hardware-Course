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

Example: **IMZC140R011M2H** (Infineon 1400 V SiC, datasheet Rev 1.00, Table 4 p.4), measured at V_DS = 1000 V:
Ciss **4830 pF**, Coss **168 pF**, Crss **15 pF**.

Ciss is about 29× Coss, but that ratio isn't the useful part. What matters is what each one costs in the circuit.

### Gate side: use gate charge, not Ciss
The quick estimate `Q = Ciss × ΔV` uses the small-signal capacitance at one bias. Here it gives 4.83 nF × 18 V =
87 nC, while the datasheet gives **Q_G = 130 nC** (0 → 18 V, Table 4 p.5). One reason is the **Miller plateau**: the
drain voltage swings while the gate voltage changes little and the driver moves charge through C_GD (Q_GD = 34 nC).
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
- **Dead-time transitions:** load current in the right direction swings the node by charging one FET's Coss and
  discharging the other's. For roughly constant current, time ≈ `(Q_oss,high + Q_oss,low) / |I_load|`. Use the charge
  over the same bus-voltage swing for both FETs. For example, with an assumed 300 nC per device, the swing takes about
  30 ns at 20 A or 300 ns at 2 A.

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
- **Dead time** prevents overlap. If you also want the Coss swing to finish before turn-on, check the load-current
  direction and how long the swing takes at light load.
- **Parallel parts add capacitance.** An anti-parallel diode adds its own capacitance to Coss (below).

## In our designs
- **Adding an anti-parallel SiC Schottky** across each FET relieves its internal body diode. Example: Luminus
  **ASA050V170B5**, 1700 V / 50 A (preliminary datasheet Rev 00), across the FET above:
  - The FET's body diode is specified at **4.2 V typ at 69.1 A** (Table 6 p.7). The Schottky is specified at
    **1.40 V typ at 50 A**. Use their forward curves at the same current and temperature to estimate current
    sharing and conduction loss during dead time.
  - The FET's body diode is rated **108 A continuous at 25 °C case, 59 A at 100 °C** (Table 5 p.6). Check that rating
    before assuming you need the extra diode.
  - **Cost:** the Schottky adds junction capacitance and can slow the node swing or increase hard-switching loss.
    Its datasheet gives **Q_C = 360 nC at 1200 V**. Compare charge for both parts over the same reverse-voltage swing.

## Related
- [[MOSFETs as Power Switches]]: read this first if FET circuits confuse you
- [[Kelvin Connections]]: keeping the gate loop free of load current (TO-247-4)
- [[Decoupling Capacitors]] (the gate driver's supply caps deliver the Q_G pulses)
- [[Schottky Diode Isolation]] (the same diode physics: low forward drop, no stored charge, but capacitance)
- Motor Control course: Gate Drivers, Dead Time, Switching Loss, Inverter Leg

## Check yourself
- Why is `Q_G = 130 nC` bigger than `Ciss × 18 V = 87 nC`? Where does the extra charge go?
- Gate-drive power at 0/18 V, 50 kHz, for the 6 FETs of a 3-phase inverter?
- Why use C_o(tr) = 368 pF and not Coss = 168 pF to estimate the dead-time swing?
- With 300 nC per FET and current in the required direction, what load current is needed for a 100 ns swing?
- A drain edge of 80 V/ns on the low-side FET: how much current does Crss push into its gate? What keeps it off?

## My notes


## Sources
- IMZC140R011M2H datasheet, Infineon, Rev 1.00 (2025-06-12): Table 3 p.4 (recommended gate voltages), Table 4 p.4–5
  (Ciss, Coss, Crss, E_oss, Q_oss, C_o(er), C_o(tr), Q_G, Q_GD, R_G,int), Table 5 p.6 and Table 6 p.7 (body diode).
- ASA050V170B5 preliminary datasheet, Luminus / Analog Power Conversion-Electronics, Rev 00 (Dec 2024), p.2: V_F,
  C, Q_C, E_C.
- Formulas (P = Q_G ΔV f, Miller plateau, dead-time swing) are standard practice (Claude, not checked against a
  specific app note); Infineon's gate-drive application notes cover them for CoolSiC.
