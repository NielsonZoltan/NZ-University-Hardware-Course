---
tags: [lab, power, measurement]
---
# Lab 2: LDO Heat and Supply Ripple

Check two power numbers by measurement instead of trusting the paper budget: how hot an LDO really gets, and how much
ripple sits on a rail. Use a MONK module on the bench (MONK-F28386D rev 1, or an N6 module once built), or any board
with a TPS745 and a buck.

Read first: [[LDO vs Buck - Heat and Efficiency]], [[Decoupling Capacitors]], [[Ferrite Beads]],
[[Power Sequencing]].

---

## You need
- Current-limited bench supply (5.0 V, limit set low for first power: LEARNINGS §4).
- Multimeter (two if possible: one for current, one for voltage).
- A thermocouple or thermal camera.
- Oscilloscope with a ×10 probe and a **short ground spring** (the long ground lead picks up its own ringing:
  LEARNINGS §3, "ringing on fast edges is the ground lead").
- A load for the 3.3 V rail: a power resistor on +3V3_OUT, or firmware that turns peripherals on.

## Safety
- Load resistors and the LDO get hot. Don't touch; measure.
- Current-limit the supply. Stop at the first surprise.

---

## Tasks

### Task 1: Predict
- Write down V_in, V_out, the load current you'll draw, and the LDO's θJA (TPS745 DRV: 80.3 °C/W, SBVS326A 6.4).
- Compute P = (V_in − V_out) × I and the predicted junction temperature at today's room temperature.

### Task 2: Measure the heat
- Power up current-limited. Record input current at idle.
- Add the load. Record input current, +3V3 voltage, and the LDO's case temperature after it settles (several minutes).
- Compare measured case temperature with your prediction. The case is cooler than the junction: by how much should it
  be? Write down your reasoning, marked **Suggested**.

### Task 3: Measure the ripple
- Probe +3V3 at a decoupling cap near the MCU, ground spring on that cap's ground pad. Turn on the scope's 20 MHz
  bandwidth limit for a first look (general practice, not checked against a source), then turn it off and compare.
- Probe the buck output the same way. Find the switching frequency. Compare the ripple with the LDO rail.
- If the board has a ferrite-filtered analog rail, probe both sides of the bead. Does the bead help? Any sign of
  ringing (LC peaking)?

### Task 4: Sequencing (if you have two channels)
- Trigger on VIN rising. Capture the rails at power-up and power-down. On an N6 module this is the MN-33 measurement:
  does +1V8_AON lag +3V3 by ≤ 250 µs, and stay ≤ +3V3 + 50 mV above 0.6 V?

---

## Done when
- [ ] Predicted vs measured LDO temperature in a table, with the difference explained
- [ ] Ripple screenshots for the LDO rail and the buck rail, with peak-to-peak values and the probe setup written down
- [ ] You can say, without notes, why the MONK-STM32N6 rev 1 moved the flash off the +3V3 LDO (MN-45c)
- [ ] An ELN entry with **Measured** and **Suggested** kept apart

## Sources
- MONK-STM32N6 Scope and Differences v0.11: MN-33, MN-45c, §10; `parts/RECHECK.md` P-01.
- HW-Project-Template LEARNINGS.md Sections 3 (scope) and 4 (bring-up).
