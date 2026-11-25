---
tags: [tips]
status: seed
---
# Hardware Tips and Tricks

Short, practical lessons from real boards and from the people who taught them. One line each, with a link to the
full note when there is one. Add the date and who it came from.

## EMC and shielding
- **Shield the noisy core and filter every crossing.** A can over the MCU and its decoupling; incoming signals
  cross on an inner layer and get a series R + C to ground just inside the wall, or the R straddles a notch in the
  wall. Fast signals need other treatment. → [[Shield Can and Boundary Filtering]] (Mik, 2026-11-25)

## Assembly
- **Practise BGAs on daisy-chain dummies first.** Split the balls into interleaved chains with test pads so a meter
  finds shorts as well as opens. (Landon / Andrew / Claude, 2026-11-25)

## Power
- **Count the LDO's heat, not just its current.** Power in an LDO = (V_in − V_out) × I. A 500 mA part in a 2×2 mm
  package can overheat long before 500 mA. (MONK-STM32N6 rev 1 +3V3 budget, 2026-11-25)
