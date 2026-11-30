---
tags: [concept, assembly, bga]
status: seed
---
# Moisture Sensitivity Level

## The idea
Plastic IC packages and BGA substrates slowly absorb water from the air. In reflow, that water turns to steam inside
the package. The pressure can crack the package or peel layers apart inside it ("**popcorning**"). Often nothing shows
outside, but the part is damaged. (general practice, not checked against a source)

The **Moisture Sensitivity Level (MSL)** says how sensitive a part is, on a scale from 1 (not sensitive) up to 6. It
comes with a **floor life**: how long the part may sit out of its sealed dry bag, in factory air, before it must be
reflowed or baked. The JEDEC standards J-STD-020 and J-STD-033 define the levels and handling. For example, MSL 3 is
usually quoted as 168 hours at ≤ 30 °C / 60 % RH. (general practice, not checked against the JEDEC standards)

- Parts ship in a **moisture barrier bag** with desiccant and a humidity indicator card.
- If the floor life is exceeded, **bake** the parts to drive the water out before reflow, at the temperature and time
  the maker gives.
- The datasheet's ordering table usually lists MSL and peak reflow temperature.

## Why it matters
BGAs are often MSL 3 or worse. A small shop opens a reel, uses ten parts and leaves the rest out for a month. Next
build, those parts can fail in ways that look like bad soldering. Every extra reflow (rework, second side, module onto
carrier) is another steam event.

## In our designs
- **Practice dummy BGA:** TopLine BGA144T.8C-DC128D is **MSL-3**, "recommend baking 24 hours @ 125C to remove moisture
  prior to soldering to PC board" (drawing 581283 Rev A, note 9).
- **Oscillator:** ECS-3225MVLC is **MSL 1** (datasheet Rev 2023, from the repo's text copy).
- **TI parts:** the TPS745 datasheet lists "MSL rating / Peak reflow" per orderable part in its packaging table
  (SBVS326A, orderable information, note 5).
- **Plan** (BGA practice plan, 2026-11-25): budget the reflow count with MSL 3 in mind, since modules see two reflows
  ([[Castellated Modules]]).
- Suggested habit (Claude, not verified as an NZ rule): write the bag-open date on every opened MSL ≥ 2 reel, and
  reseal with fresh desiccant.

## Related
- [[Reflow Soldering and Profiles]]
- [[Solder Paste and Stencils]]
- [[Daisy-Chain Test Coupons]]: the practice parts need baking too

## Check yourself
- What physically happens to a damp package in reflow?
- What does "floor life" mean?
- The TopLine dummy BGA says MSL-3. What do you do before soldering it?
- Where in a datasheet do you find a part's MSL?
- Why does a module that's reflowed twice make MSL matter more?

## My notes


## Sources
- TopLine BGA144T.8C-DC128D drawing 581283 Rev A, sheet 1, note 9.
- ECS-3225MVLC datasheet Rev 2023 (MONK-STM32N6 `docs/datasheets/md/` text copy): MSL 1.
- TPS745 SBVS326A, packaging / orderable information, note 5.
- BGA practice plan agreed 2026-11-25 (Claude's project memory).
- MSL scale, floor-life example, J-STD-020 / J-STD-033: general practice, not checked against the standards.
