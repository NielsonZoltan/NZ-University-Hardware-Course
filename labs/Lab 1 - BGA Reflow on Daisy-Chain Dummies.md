---
tags: [lab, assembly, bga]
---
# Lab 1: BGA Reflow on Daisy-Chain Dummies

Solder dummy BGAs with our real process (stencil, TS391SNL paste, LumenPnP, oven) and prove every joint with a meter,
before a real STM32N6 goes on a board. This is the hands-on part of MN-03 / O-13.

Read first: [[Daisy-Chain Test Coupons]], [[Solder Paste and Stencils]], [[Reflow Soldering and Profiles]],
[[Moisture Sensitivity Level]].

---

## You need
- Daisy-chain dummies: TopLine BGA144T.8C-DC128D (0.8 mm, the N6 stand-in) and BGA24T1.0C-DC057AD (the memory
  stand-in), or the Practical Components CABGA192 / CABGA36 parts, plus a practice board that matches them.
- The dummy's daisy-chain drawing / netlist (NZ Datasheets, Materials & Consumables).
- Chip Quik TS391SNL paste, the stencil for the practice board, squeegee, IPA and wipes.
- LumenPnP (or tweezers and a microscope for hand placement), the reflow oven.
- A thermocouple and logger (or meter with a thermocouple input), Kapton tape, a scrap board.
- A multimeter with a continuity / low-ohms range. A bake oven that holds 125 °C.

## Safety
- Hot boards and oven: gloves, let it cool. Flux fumes: ventilation.
- Paste is a metal powder in flux: gloves, wash hands, no food on the bench.

---

## Tasks

### Task 1: Read the parts before touching them
- From the drawing, write down: ball diameter, pitch, pad size, mask-defined or copper-defined pad, MSL.
  (BGA144T.8C-DC128D: ball 0.406 mm, SMD opening 0.33 mm, pad Cu 0.43 mm, MSL-3; drawing 581283 Rev A notes 3–9.)
- Draw the chain(s) on a copy of the ball map: package-side pairs in one colour, board-side pairs in another. Mark the
  two chain ends and any test pads.
- Work out the stencil's area ratio for the smallest aperture. Is it ≥ 0.66?

### Task 2: Bake
- The parts are MSL-3. Bake per the drawing (24 h at 125 °C) unless they're fresh from a sealed dry bag within floor
  life. Log the bag-open date.

### Task 3: Measure the profile first
- Tape a thermocouple to a pad in the middle of a scrap board of the same thickness. Run the oven's profile.
- Compare with TS391SNL's recommended profile (Rev 1.2 p.2): soak 150–175 °C, liquidus 217 °C, peak about 249 °C.
  Adjust the oven until the *board* follows it. Save the log.

### Task 4: Print, inspect, place, reflow
- Stir the paste, print one board, and look at every BGA site under the microscope: full, square deposits, no smears.
  Wipe and re-print if not. Note how long the paste has been out (stencil life > 12 h only in dry air).
- Place the dummies (machine or hand). Check alignment to the silk outline and pin-1 corner.
- Reflow with the measured profile.

### Task 5: Test
- Measure each chain end to end. Record the resistance.
- If your board has several chains: measure every chain-to-chain pair. Anything other than open is a short.
- If a chain is open: use the taps to find the section; note which balls.

### Task 6: Second reflow
- Put one good board through the profile again (a module sees two reflows on a carrier). Re-measure. Did any
  reading change?

---

## Done when
You're finished when you can do these, not when you've spent a set time on it.

- [ ] At least 3 boards built with the same settings, every chain closed, every chain-to-chain pair open
- [ ] A measured profile log that matches the paste's recommended profile, saved with the lab notes
- [ ] Results written as an ELN entry: settings, measurements (**Measured**), and what you think caused any failure
      (**Suggested**), kept apart (LEARNINGS P11)
- [ ] You can explain to Mik why a single daisy chain can't find a solder bridge, and how interleaved chains do
- [ ] Second-reflow result recorded

## Sources
- MONK-STM32N6 Scope and Differences v0.11, MN-03 and O-13.
- TopLine drawing 581283 Rev A; Chip Quik TS391SNL250 Rev 1.2.
- HW-Project-Template LEARNINGS.md (P11, Section 4) and CHECKLIST.md Phase 5.
