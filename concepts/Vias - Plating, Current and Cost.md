---
tags: [concept, layout, power, fabrication]
status: seed
---
# Vias - Plating, Current and Cost

## The idea
A via is a hole through the board whose wall is plated with copper, joining the layers it passes through.

**How it's made** (plated through-hole, PTH):
1. **Laminate** all copper layers and dielectrics into one board.
2. **Drill** through the whole stack. The drill cuts each inner layer's copper where the via lands, so a bare copper
   edge is exposed on the hole wall.
3. **Desmear**: clean resin smear off those inner-layer copper edges so the plating bonds to them.
4. **Electroless copper**: a thin chemical seed layer (about 0.5-1 µm) on the bare FR-4 wall, so the hole conducts.
5. **Electroplate** the wall (and the outer layers) up to the finished barrel thickness, typically about 18-25 µm.

**The barrel carries the current, not the ring.** The ring (annular ring: the pad around the hole on each layer) only
connects the barrel to that layer's trace or plane. Current going from one layer to another flows down the plated
wall, whose cross-section is about

$$A_{barrel} \approx \pi \cdot d_{hole} \cdot t_{plating}$$

So a **bigger hole** (or thicker plating) carries more current. A bigger *diameter* with the same hole does not. For
more current, put vias **in parallel**.

**Worked example** (0.30 mm hole, 18 µm plating assumed, 1.6 mm board):
- A = π × 0.30 × 0.018 ≈ 0.017 mm² ≈ 26 mil².
- Resistance: R = ρL/A = 1.72e-8 × 1.6e-3 / 1.7e-8 ≈ **1.6 mΩ**.
- Current, using the [[Trace Current Capacity]] formula with the inner-layer k = 0.024 (conservative: a short via tied to
  planes runs cooler than a buried trace): ΔT 10 °C ≈ **0.7 A**, ΔT 20 °C ≈ **1.0 A**.
- Same plating, 0.25 mm hole ≈ 0.62 A; 0.20 mm ≈ 0.53 A at 10 °C.

**Aspect ratio** = board thickness ÷ hole diameter. Plating solution must flow down the hole, so narrow, deep holes
plate thinner in the middle. 1.6 mm / 0.20 mm = 8:1; 1.6 / 0.30 ≈ 5.3:1. Lower is easier to plate evenly. This is one
reason fabs charge more for small holes.

**What the ring is for:** the drill wanders a little, and the ring keeps copper all the way around the hole when it
does. Fabs state a minimum: "via diameter ≥ hole + 0.1 mm, 0.15 mm preferred" at JLCPCB, i.e. a 0.05 / 0.075 mm ring.

## Why it matters
- **Current:** a power path that changes layer through one small via can be the hottest, highest-resistance point on
  the rail. Count the vias at each layer change, not just on the whole net.
- **Cost:** fab pricing has hole-size thresholds. At JLCPCB, choosing any via hole below 0.3 mm on the order form adds a
  via fee and forces a 4-wire Kelvin test and plugged vias (about $51 on a small 6-layer order, 2026-12-02). Their help
  text says 0.2 mm holes are free at ≥ 0.45 mm diameter on multilayer boards, but the quote form doesn't offer that
  combination: **trust the quote form, not the help text.**
- **Density:** a BGA at 0.8 mm pitch only fits a 0.45 mm via between balls (see [[BGA Fan-out and Escape Routing]]),
  so the hole is what gives: 0.45 / 0.30 leaves a 0.075 mm ring.

## In our designs
- **MS-11 (Landon 2026-12-02):** every MONK via hole ≥ 0.30 mm. Series vias 0.45/0.30 (BGA dog-bone), 0.50/0.30
  (default), 0.60/0.30, 0.80/0.40; minimum hole 0.30 mm so DRC flags a surcharge via; minimum via annular ring
  0.10 → 0.075 mm (JLCPCB's preferred margin). Was 0.45/0.20 + 0.50/0.25.
- **MONK-STM32N6-VFBGA178:** 772 vias converted to 0.30 mm holes, DRC clean. Loading check: VDDCORE 1.2 A over 10 vias,
  +3V3 over 22, fine. +1V8_SMPS has single-via layer changes carrying up to 0.76 A (about the conservative 10 °C
  figure), so a second via went in beside the busiest one.
- Bigger via *diameter* (0.45 → 0.50) was tried and gave 499 clearance errors in the BGA field: no current benefit, and
  it doesn't fit.

## Related
- [[Trace Current Capacity]]: the IPC formula used for the barrel
- [[BGA Fan-out and Escape Routing]]: the dog-bone via and its size limit
- [[PCB Stack-up]]: board thickness sets via length and aspect ratio

## Check yourself
- Put the PTH steps in order: electroplate, drill, laminate, electroless seed, desmear.
- Why doesn't a bigger via diameter (same hole) carry more current? What does?
- Work out the barrel cross-section of a 0.30 mm hole with 20 µm plating, in mm².
- What is aspect ratio, and why is 8:1 harder for the fab than 5:1?
- What did the JLCPCB quote form charge for a 0.2 mm hole, and why was the help text misleading?

## My notes


## Sources
- IPC-2221B Section 6.2 (current vs cross-section, the formula reused for the barrel).
- JLCPCB PCB capabilities page and the order form's "Min via hole size/diameter" help text (fab profile
  `fab/jlcpcb-6layer.toml`, read 2026-11-23; quote checked 2026-12-02).
- Plating thickness 18-25 µm: typical fab values (assumed 18 µm above; IPC-6012 sets the class minimums, not read here).
- MONK-Infra MS-11 (Module Standard Section 12); MONK-STM32N6-VFBGA178 `hardware/monk/layout_study/README.md` (2026-12-02).
