---
tags: [concept, assembly, bga]
status: seed
---
# Reflow Soldering and Profiles

## The idea
**Reflow** melts the printed paste in an oven so every joint solders at once. The **profile** is the temperature
against time the board must follow. A typical lead-free profile has four parts (general practice, not checked against
a source):

1. **Preheat / ramp:** warm the whole board steadily, so big and small parts heat evenly and nothing cracks.
2. **Soak:** hold below melting (roughly 150–180 °C) so the flux activates and temperatures even out.
3. **Reflow:** go above the alloy's **liquidus** (the temperature where it's fully melted) to a **peak**, and stay
   above liquidus long enough for the solder to wet and for BGA balls to collapse and self-align.
4. **Cool:** come down at a controlled rate.

The profile is for the **joints**, not the oven's setting. A thermocouple on a real (scrap) board tells you what the
joints actually see.

**Second reflow:** if a finished board is reflowed again (e.g. a module onto a carrier), its own joints melt again.
Every part has a limit on how many reflow cycles it may see.

**Step soldering** (general practice, not checked against a source): use a lower-melting alloy for the second step
(e.g. a tin-bismuth paste, around 140 °C) so the first board's SAC305 joints don't melt again. The cost: a second paste,
and lower-melting joints that are weaker in heat and vibration.

## Why it matters
Too cold → grainy, weak joints and BGA balls that never collapse (opens). Too hot or too long → damaged parts, warped
board, burnt flux. BGA joints can't be inspected by eye, so the profile has to be right by measurement.

## In our designs
- **Paste profile** (TS391SNL250 Rev 1.2, p.2, "Recommended Profile ... designed as a starting point for process
  optimization"): the chart marks 150 °C and 175 °C (soak), **217 °C (liquidus)** and a **249 °C peak**, on a time axis
  to about 270 s. Melting point 217–220 °C (p.1): SAC305 starts
  to melt at 217 °C (solidus) and is fully melted by about 220 °C (true liquidus). The chart labels 217 °C "liquidus".
- **Modules are reflowed twice** (Module Standard 9): their own assembly, then onto the carrier. Peak 260 °C, SAC305 on
  the module. The PTS810 button and the ECS oscillator allow **2 cycles**, so no reflow rework once a module is on a
  carrier (Lessons D8).
- **Plan** (BGA practice plan, 2026-11-25): keep the same SAC305 for module and carrier rather than step soldering,
  budget the reflow count, and include a **second-reflow test** on the practice coupon.
- **Measure it** (LEARNINGS §4, CHECKLIST Phase 5): confirm the paste alloy before choosing a profile; thermocouple on a
  scrap board, because the oven's own sensor can be 5–10 °C off.
- **Board material** (Module Standard 9): FR-4 Tg ≥ 170 °C; parts rated ≥ 125 °C where available.

## Related
- [[Solder Paste and Stencils]]
- [[Moisture Sensitivity Level]]: moisture turns to steam in reflow
- [[Castellated Modules]]: why modules see two reflows
- [[Daisy-Chain Test Coupons]]: how to check a profile without X-ray

## Check yourself
- Name the four zones of a reflow profile and what each one is for.
- What is liquidus, and what is it for SAC305?
- Why must the profile be measured on a board and not read off the oven?
- Why does a MONK module limit reflow rework after it's on a carrier?
- What's the trade-off of step soldering with a low-melt alloy?

## My notes


## Sources
- Chip Quik TS391SNL250 datasheet Rev 1.2, p.1 (melting point) and p.2 (recommended profile chart).
- MONK Series - Module Standard v0.2, Section 9; Lessons from MONK-F28386D Rev 1, D8.
- HW-Project-Template LEARNINGS.md Section 4; CHECKLIST.md Phase 5.
- BGA practice plan agreed 2026-11-25 (Landon / Andrew, recorded in Claude's project memory, not in a repo doc yet).
- Profile zones and step soldering: general practice, not checked against a source.
