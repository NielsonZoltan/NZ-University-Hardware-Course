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

Put a meter on the two ends: low resistance = every joint in the chain is good. One unsoldered ball (an **open**)
breaks the chain.

**The weakness: a plain chain finds opens, not shorts.** A solder **bridge** (short) between two neighbouring balls in
the same chain just skips part of the chain: the reading drops a little or not at all. You'd never notice.

Ways to catch shorts too:
- **Interleaved chains.** Split the balls into several chains so that **neighbouring balls are always on different
  chains** (e.g. by row and column parity: four chains). A bridge between neighbours then shows as continuity between
  two chains that should be isolated. Measure every chain-to-chain pair.
- **Taps.** Test pads along a chain (e.g. one per row) shorten the search for where an open or short is.
- **Andrew's resistor ladder** (BGA practice plan, 2026-11-25, for the BGA24 memory stand-in): put **binary-weighted
  resistors** (R, 2R, 4R, ...) in the chain between ball groups. A bridge shorts out a particular set of resistors, so
  the change in the end-to-end reading identifies **exactly where** the bridge is. (How it works: Claude's reading of
  the idea, to confirm with Andrew.)

## Why it matters
Proving the process (paste, stencil, placement, profile) on cheap dummies is far cheaper than finding a bad joint on a
$26 MCU, and it gives numbers instead of a feeling.

## In our designs
- **MN-03 (Landon 2026-11-13): BGA assembly in-house** (LumenPnP + oven). "Prove the BGA process first: daisy-chain
  dummy BGAs at 0.8 mm (e.g. TopLine) to tune stencil, paste and profile, checked by continuity, and X-ray if it can be
  reached." Open item O-13.
- **Stand-ins in the NZ datasheet store** (Materials & Consumables): TopLine **BGA144T.8C-DC128D** (144 balls, 0.8 mm,
  12 mm: the N6 stand-in), **BGA24T1.0C-DC057AD** (BGA24, 1.0 mm: the memory stand-in), BGA192T.8C-DC165D; Practical
  Components / Amkor CABGA192 and CABGA36 dummies with their netlists. The Practical Components drawing says "do not
  design to this image" and the vendor says confirm the netlist by your own test.
- **Plan** (2026-11-25): first, the makers' dummies on their own eval boards (opens only). Later, our own coupon on a
  JLC order: the real 12 mm N6 footprint with **4 interleaved chains (row/column parity) + row taps**; the BGA24 with
  Andrew's resistor ladder; test pads; and a **second-reflow** test.
- **Production test later** (O-17): boundary scan of the N6 balls to the castellations through a fixture, plus sample
  X-ray.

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
- MONK-STM32N6 - Scope and Differences v0.11: §1 Verdict (Assembly row), MN-03, O-13, O-17.
- NZ Datasheets README (Materials & Consumables rows: TopLine and Practical Components dummies, netlists).
- BGA practice plan agreed 2026-11-25 (Landon / Andrew; recorded in Claude's project memory, not yet in a repo doc).
- Chain topology and short-detection reasoning: general practice and Claude's explanation, not checked against a
  source.
