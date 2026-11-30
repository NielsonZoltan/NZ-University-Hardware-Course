---
tags: [concept, verification, schematic, layout]
status: seed
---
# ERC, DRC and Netlist Checks

## The idea
Three automatic checks, each catching a different kind of mistake:

- **ERC** (electrical rules check) on the **schematic**: every pin has a type (input, output, power in, power out,
  passive...). ERC flags pins left unconnected, two outputs driving one net, or a power input with nothing driving it.
- **DRC** (design rules check) on the **PCB**: copper too close together, traces too thin, unrouted connections, and
  whether the board still matches the schematic (**parity**).
- **Netlist diff:** compare the design's actual connections, pin by pin, against an **independent statement of
  intent**. On MONK boards that's the **plaintext schematic**: a text file listing every part and the exact netlist,
  written first.

**ERC 0 doesn't mean "connected as intended".** ERC only knows pin types. Two labels that accidentally share a name join
two nets, and ERC sees nothing wrong. Only a comparison against what you *meant* catches that.

**PWR_FLAG** (KiCad): ERC complains "power input not driven" when a rail comes from a connector or through a passive
part (a ferrite, an inductor), because no pin of type power-output drives it. A PWR_FLAG symbol tells ERC "this net is
driven". Use it only where that's true, and say why.

## Why it matters
These checks are cheap, and a wrong net found after the order costs a board revision. But each only checks what it
knows. A person still has to review intent: "DRC 0 ≠ ready to build" (CHECKLIST Gate 3).

## In our designs
- **The lesson** (Lessons from MONK-F28386D Rev 1, P2; LEARNINGS P1): on a JLCPCB build, "ERC passed but a label
  collision shorted two nets". Rule: write the intent (plaintext schematic) first; diff the KiCad netlist against it
  pin for pin, every sheet.
- **A sheet is done only after all three** (Module Standard 11; CHECKLIST Phase 2): ERC 0 errors → render reviewed by a
  person → `tools/netlist_diff.py` 0 differences.
- **Netlist diff caught real faults:** a `.kicad_pro` copied from another board re-pointed every symbol instance; "Netlist
  diff after every KiCad save caught it" (Lessons P7). MN-15 / MN-24 / MN-25 report "netlist diff 0, ERC 0" after big
  edits.
- **PWR_FLAGs on the N6 module** (Plaintext Schematic): on VIN (comes in on the edge pads), GND, +1V8_SMPS, and on
  VDDCORE, VDDA18PMU, VDDA18ADC and +1V8_IO, "fed by a passive or the internal SMPS". MN-31 accepted 4 ERC warnings
  (bidirectional USB pins tied to GND) as recorded decisions.
- **DRC at release** (Layout Guide 6, row 1): `kicad-cli pcb drc --refill-zones --schematic-parity` → 0 errors,
  0 parity, 0 unconnected.
- **What DRC is *not* for** (MS-08, Landon 2026-11-23): proximity / crosstalk spacing is a **post-route study**, never
  DRC rules: as live rules they flooded DRC (~52 accepted hits became ~250 errors).
- **Audit against datasheets at Gate 2** (LEARNINGS P16): MONK-STM32N6's release-time audit found 4 datasheet
  violations (PWM on a boot-ROM UART pin, NRST cap 10× over, unused USB pins floating, missing VDDSMPS caps). Checks
  at release should confirm, not discover.
- **Wired nets lose their names** (LEARNINGS §3): replace a label with a wire and KiCad names the net
  `Net-(U102-SW)`. Anything keyed on names (net classes, placement pairs) must be rechecked.

## Related
- [[Schottky Diode Isolation]], [[Decoupling Capacitors]]: two of the audit findings
- [[Daisy-Chain Test Coupons]]: checking connectivity on the real board
- [[Hardware Tips and Tricks]]

## Check yourself
- Give an example of a wiring mistake ERC can't see. What check catches it?
- What does a PWR_FLAG tell ERC, and when would placing one hide a real problem?
- What does "schematic parity" mean in a DRC run?
- Why isn't crosstalk spacing a DRC rule on MONK boards?
- What three steps make a schematic sheet "done"?

## My notes


## Sources
- MONK Series - Lessons from MONK-F28386D Rev 1, P2, P7; Module Standard v0.2, Sections 8 (MS-08) and 11.
- HW-Project-Template LEARNINGS.md: P1, P16, Section 3 (KiCad); CHECKLIST.md Phases 2–3, Gate 3.
- MONK-STM32N6 - Plaintext Schematic (PWR_FLAG rows); Reusable Blocks v0.1 (#FLG101–104).
- MONK-STM32N6 - Layout Guide v0.11, Section 6; Scope and Differences v0.11, MN-15, MN-24, MN-25, MN-31.
- ERC / DRC definitions: general KiCad practice.
