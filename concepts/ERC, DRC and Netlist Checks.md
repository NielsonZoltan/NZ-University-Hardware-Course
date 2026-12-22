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
  intent**. We use a **plaintext schematic**: a text file listing every part and the exact netlist,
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
- **The lesson:** ERC can pass while two labels that share a name short two nets. Rule: write the intent (plaintext
  schematic) first; diff the KiCad netlist against it pin for pin, every sheet.
- **A sheet is done only after all three:** ERC 0 errors → render reviewed by a person → `tools/netlist_diff.py`
  0 differences.
- **What a netlist diff catches:** a `.kicad_pro` copied from another board can re-point every symbol instance. Diff
  after every KiCad save.
- **PWR_FLAGs:** on the board's supply input and GND, and on rails fed through a passive or by the MCU's internal
  regulator. Record every ERC warning you accept, with the reason.
- **DRC at release:** `kicad-cli pcb drc --refill-zones --schematic-parity` → 0 errors, 0 parity, 0 unconnected.
- **Crosstalk checks:** encode known clearances as targeted DRC rules. Use a separate study to assess coupling when
  the minimum spacing alone cannot account for parallel run length or the return path.
- **Audit against datasheets before layout** (LEARNINGS P16). Typical finds: a PWM on a pin the boot ROM drives, too much
  capacitance on reset, unused USB pins left floating, missing supply caps. Checks at release should confirm, not
  discover.
- **Wired nets lose their names** (LEARNINGS §3): replace a label with a wire and KiCad names the net after a pin, like
  `Net-(U1-SW)`. Anything keyed on names (net classes, placement pairs) must be rechecked.

## Related
- [[Schottky Diode Isolation]], [[Decoupling Capacitors]]: two things an audit checks
- [[Daisy-Chain Test Coupons]]: checking connectivity on the real board
- [[Hardware Tips and Tricks]]

## Check yourself
- Give an example of a wiring mistake ERC can't see. What check catches it?
- What does a PWR_FLAG tell ERC, and when would placing one hide a real problem?
- What does "schematic parity" mean in a DRC run?
- Which crosstalk concerns can a clearance rule catch, and which need extra analysis?
- What three steps make a schematic sheet "done"?

## My notes


## Sources
- HW-Project-Template LEARNINGS.md: P1, P16, Section 3 (KiCad); CHECKLIST.md Phases 2–3, Gate 3.
- [KiCad PCB Editor documentation, Custom Design Rules](https://docs.kicad.org/master/en/pcbnew/pcbnew.html#custom_design_rules).
