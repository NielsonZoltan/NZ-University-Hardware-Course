---
tags: [concept, assembly, verification, bga]
status: seed
---
# Daisy-Chain Test Coupons

## The idea
You can't see BGA joints. Without an X-ray, you need an electrical way to know whether every ball soldered. A
**daisy-chain dummy** is a BGA with no real chip inside: the package connects balls together in **pairs**. A **test
coupon** (practice board) connects the *other* pairs on the board side. Together they make one long series chain that
zig-zags through every ball:

```
pad─ball═ball─pad─ball═ball─pad ...   (═ inside the package, ─ on the board)
```

Put a meter on the two ends. One unsoldered ball (an **open**) breaks the intended chain. A low resistance reading
shows a conducting path, which can also include unintended bridges.

**A continuity check on one chain can miss shorts.** A solder bridge between balls in the same chain can bypass
part of it while the meter still shows continuity.

Ways to catch shorts too:
- **Interleaved chains.** Split the balls into several chains so that **neighbouring balls are always on different
  chains** (e.g. by row and column parity: four chains). A bridge between neighbours then shows as continuity between
  two chains that should be isolated. Measure every chain-to-chain pair.
- **Taps.** Test pads along a chain (e.g. one per row) shorten the search for where an open or short is.
- **Resistor ladder:** put **binary-weighted resistors** (R, 2R, 4R, ...) in the chain between ball groups. A single
  low-resistance bridge can bypass a distinguishable set of resistors, narrowing the search to those groups.
  This proposed method requires a check of resistor tolerances and measurement resolution.

## Why it matters
Proving the process (paste, stencil, placement, profile) on cheap dummies is far cheaper than finding a bad joint on a
real MCU, and it gives numbers instead of a feeling.

## In our designs
- **BGA assembly in-house** (LumenPnP + oven). Prove the process first: daisy-chain dummy BGAs to tune stencil, paste
  and profile, checked by continuity, and by X-ray if one can be reached.
- **Stand-ins:** TopLine **BGA144T.8C-DC128D** (144 balls, 0.8 mm, 12 mm: MCU stand-in), **BGA24T1.0C-DC057AD** (BGA24,
  1.0 mm: memory stand-in), BGA192T.8C-DC165D; Practical Components / Amkor CABGA192 and CABGA36 dummies with their
  netlists. The Practical Components drawing says "do not design to this image" and the vendor says confirm the
  netlist by your own test.
- **Plan:** first, the makers' dummies on their own eval boards (opens only). Later, our own coupon: a real MCU footprint
  with **4 interleaved chains (row/column parity) + row taps**; the BGA24 with the resistor ladder; test pads; and a
  **second-reflow** test.
- **Production test later:** boundary scan of the MCU's balls to the module edge through a fixture, plus sample X-ray.

## Related
- [[Solder Paste and Stencils]], [[Reflow Soldering and Profiles]], [[Moisture Sensitivity Level]]
- [[BGA Fan-out and Escape Routing]]: the coupon uses the real footprint and fan-out
- [[ERC, DRC and Netlist Checks]]: the same "check connectivity, don't assume" idea
- Lab: [[Lab 1 - BGA Reflow on Daisy-Chain Dummies]]

## Check yourself
- Why does a single daisy chain miss a solder bridge?
- Sketch a 4 × 4 ball grid split into four interleaved chains so no two neighbours share a chain.
- With four chains, how many chain-to-chain measurements check for shorts?
- In a ladder of 1 k, 2 k, 4 k, 8 k, a bridge shorts out the 2 k and 4 k. What does the meter read instead of 15 k?
- Why must you check a vendor's daisy-chain netlist yourself?

## My notes


## Sources
- TopLine and Practical Components drawings and netlists for the dummies.
- Chain topology and short-detection reasoning: general practice and Claude's explanation, not checked against a
  source.
