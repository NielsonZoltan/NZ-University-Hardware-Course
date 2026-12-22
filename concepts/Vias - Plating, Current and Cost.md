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

So a **bigger hole** or thicker plating gives the barrel more copper area and lowers its resistance. A bigger pad
with the same hole leaves barrel area unchanged. For more capacity, put vias **in parallel**.

**Worked example** (0.30 mm hole, 18 µm plating assumed, 1.6 mm board):
- A = π × 0.30 × 0.018 ≈ 0.017 mm² ≈ 26 mil².
- Resistance: R = ρL/A = 1.72e-8 × 1.6e-3 / 1.7e-8 ≈ **1.6 mΩ**.
- **Starting number: about 0.7-0.8 A for a 10 °C rise.** The [[Trace Current Capacity]] formula with the inner-layer
  k = 0.024 gives ≈ 0.7 A (≈ 1.0 A at 20 °C). TI's table lists 0.84 A for a 12 mil (0.30 mm) via on a 1 oz board.
- That's for a first via count, not a rating. The real rise depends on the surrounding copper, layer connections and
  cooling. Use the barrel resistance for voltage drop and I²R loss.

**Aspect ratio** = board thickness ÷ hole diameter. Plating solution must flow down the hole, so narrow, deep holes
plate thinner in the middle. 1.6 mm / 0.20 mm = 8:1; 1.6 / 0.30 ≈ 5.3:1. Lower is easier to plate evenly. This is one
reason fabs charge more for small holes.

**What the ring is for:** the drill wanders a little, and the ring keeps copper all the way around the hole when it
does. Fabs state a minimum: "via diameter ≥ hole + 0.1 mm, 0.15 mm preferred" at JLCPCB, i.e. a 0.05 / 0.075 mm ring.

## Why it matters
- **Current:** a power path that changes layer through one small via can be the hottest, highest-resistance point on
  the rail. Count the vias at each layer change, not just on the whole net.
- **Cost:** fab pricing has hole-size thresholds. At JLCPCB, choosing any via hole below 0.3 mm on the order form adds a
  via fee and forces a 4-wire Kelvin test and plugged vias (quote form checked 2026-12-02). Their help
  text says 0.2 mm holes are free at ≥ 0.45 mm diameter on multilayer boards, but the quote form doesn't offer that
  combination: **trust the quote form, not the help text.**
- **Density:** a BGA at 0.8 mm pitch only fits a 0.45 mm via between balls (see [[BGA Fan-out and Escape Routing]]),
  so the hole is what gives: 0.45 / 0.30 leaves a 0.075 mm ring.

## In our designs
- **House rule: every via hole ≥ 0.30 mm.** Our sizes are 0.45/0.30 (BGA dog-bone), 0.50/0.30 (default), 0.60/0.30 and
  0.80/0.40. Set the minimum hole to 0.30 mm so DRC flags a surcharge via, and the minimum via annular ring to 0.075 mm
  (JLCPCB's preferred margin).
- **Check single-via layer changes.** A rail can have plenty of vias in total and still squeeze through one of them. Add a
  second via beside the busiest.
- A bigger via *diameter* (0.45 → 0.50) in a 0.8 mm BGA field brings no current benefit, and it doesn't fit.

## Related
- [[Trace Current Capacity]]: the IPC formula used for the barrel, and the surrounding traces
- [[BGA Fan-out and Escape Routing]]: the dog-bone via and its size limit
- [[PCB Stack-up]]: board thickness sets via length and aspect ratio

## Check yourself
- Put the PTH steps in order: electroplate, drill, laminate, electroless seed, desmear.
- Why doesn't a bigger via diameter (same hole) carry more current? What does?
- Work out the barrel cross-section of a 0.30 mm hole with 20 µm plating, in mm².
- What is aspect ratio, and why is 8:1 harder for the fab than 5:1?
- Why trust a fab's quote form over its help text on small holes?

## My notes


## Sources
- IPC-2221B Section 6.2 (current vs cross-section, the formula reused for the barrel).
- [TI SLVA959B, §3.1, Table 3-1, Via Current Capacity](https://www.ti.com/lit/an/slva959b/slva959b.pdf).
- [JLCPCB quote form](https://cart.jlcpcb.com/quote): form options checked 2026-12-02; "Min via hole size/diameter" help
  text read 2026-11-23.
- Plating thickness 18-25 µm: typical fab values (assumed 18 µm above; IPC-6012 sets the class minimums, not read here).
