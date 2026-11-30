---
tags: [concept, assembly, bga]
status: seed
---
# Solder Paste and Stencils

## The idea
**Solder paste** is tiny solder balls (powder) mixed into **flux** (a sticky chemical that cleans the metal so solder
wets it). It's printed onto the pads through a **stencil**: a thin steel sheet with an opening (**aperture**) over each
pad. A squeegee wipes paste across; paste fills the apertures; the stencil lifts off and leaves a paste "brick" on each
pad. Parts are placed into the paste, then the board is reflowed.

Words on a paste label:
- **Alloy**, e.g. SAC305 = Sn96.5 / Ag3.0 / Cu0.5 (tin, silver, copper), lead-free.
- **Type** = powder size. Type 4 = 20–38 µm. Finer powder prints smaller apertures. (TS391SNL datasheet gives 20–38 µm
  for its T4.)
- **No-clean** flux: the residue may stay on the board.

**Area ratio** decides whether paste releases from an aperture or sticks in it:

$$AR = \frac{\text{opening area}}{\text{aperture wall area}}, \qquad \text{round: } AR = \frac{d}{4t}$$

d = aperture diameter, t = stencil thickness. The usual minimum is **AR ≥ 0.66** (general practice, IPC-7525 family;
not checked against the standard). Below that, paste stays in the hole and the pad gets too little.

Examples:
- N6 VFBGA264 footprint: 0.40 mm paste opening for a 0.10 mm stencil (DS14791 Table 139, Scope O-21b):
  AR = 0.40 / 0.40 = **1.0**. Fine.
- A 0.33 mm aperture with a 0.125 mm stencil: 0.33 / 0.5 = **0.66**. Right at the limit.

## Why it matters
Most BGA defects start at the print: too little paste → opens; too much or smeared → bridges (shorts) under the part,
where you can't see them without X-ray.

## In our designs
- **Paste: Chip Quik TS391SNL** (TS391SNL250 datasheet Rev 1.2): SAC305, Type 4, no-clean (ROL0), 88.5 % metal,
  melting point 217–220 °C. Thermally stable: stored at room temperature 20–25 °C, no refrigeration, no warm-up.
  **Stencil life > 12 h at 20–50 % RH**, > 4 h at 50–70 % RH (22–28 °C). Stir 2–3 minutes before use if from a jar.
- **Lesson** (HW-Project-Template LEARNINGS §4): confirm the alloy before choosing a profile; paste on the stencil
  lasts hours, not overnight.
- **Dummy BGA pads** (TopLine BGA144T.8C-DC128D, drawing 581283 Rev A, notes 3–5): ball 0.406 mm before reflow,
  **solder-mask-defined** pad opening 0.33 mm, pad copper 0.43 mm. "Solder-mask-defined" means the mask opening, not
  the copper, sets the pad edge.
- **Stencil thickness:** ST's land pattern assumes 0.10 mm (O-21b). TI's TPS745 example stencil is 0.125 mm
  (SBVS326A, DRV0006A example stencil design). One stencil serves both, so check the smallest apertures at the chosen
  thickness.
- **In-house assembly** (MN-03): LumenPnP + oven; prove the process on dummies first: [[Daisy-Chain Test Coupons]].

## Related
- [[Reflow Soldering and Profiles]]
- [[Moisture Sensitivity Level]]
- [[Daisy-Chain Test Coupons]]
- [[BGA Fan-out and Escape Routing]]: dog-bones keep vias out of the paste pads

## Check yourself
- What do "SAC305" and "Type 4" each tell you?
- Write the area-ratio formula for a round aperture. Compute it for 0.40 mm in a 0.10 mm stencil.
- Why does a low area ratio cause opens?
- How long can TS391SNL sit on the stencil in a dry room? In a humid one?
- What's the difference between a solder-mask-defined and a copper-defined pad?

## My notes


## Sources
- Chip Quik TS391SNL250 datasheet Rev 1.2 (NZ Datasheets, Materials & Consumables), p.1.
- TopLine BGA144T.8C-DC128D drawing 581283 Rev A, sheet 1 notes 3–5.
- MONK-STM32N6 - Scope and Differences v0.11, O-21b (DS14791 Table 139), MN-03.
- TPS745 SBVS326A, DRV0006A example stencil design (from the repo's text copy).
- HW-Project-Template LEARNINGS.md, Section 4.
- Area-ratio formula and 0.66 minimum: general practice, not checked against IPC-7525.
