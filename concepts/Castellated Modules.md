---
tags: [concept, layout, assembly, modules]
status: seed
---
# Castellated Modules

## The idea
A **castellated module** is a small PCB whose edge connections are **plated holes cut in half** by the board edge. The
half-holes look like the battlements of a castle. The module sits flat on a bigger **carrier** board and is soldered
down by those half-holes, like a big surface-mount chip. No connector needed.

What's special:
- The board house must offer **castellated holes** as a process: they plate the holes, then route the edge through
  them. Cutting through ordinary plated holes tears the barrels out.
- The edge has to be **routed** (milled), so the module is made in a panel with tabs, not just scored.
- The module bottom touches the carrier, so it carries **no parts**, is fully masked, and every via is **tented**
  (covered with mask) so nothing shorts to the carrier.
- The module gets **reflowed twice**: once when it's built, once onto the carrier.

## Why it matters
One module design can drop onto many carriers. But the pad layout is a **contract**: once carriers exist, every pad's
position and function is fixed.

## In our designs
- **MONK edge** (Module Standard 3.1): 1.27 mm pitch; each position is two plated holes at right angles to the edge,
  joined by one pad on both layers. The outer hole is cut by the edge (the castellation); the inner hole stays whole
  for a 1.27 mm header or a wire.
- **MS-09 (Landon 2026-11-24): 0.7 mm drill, 1.1 mm pad**: common 1.27 mm headers have 0.40 mm square pins (0.57 mm
  across corners); at 0.6 mm they jam.
- **Fab:** JLCPCB castellated option (≥ 0.6 mm half-holes); **ENIG finish**, because JLCPCB plates castellated edges on
  ENIG only (Module Standard 8, MS-08). Panel with a routed frame, tabs and mouse bites; no copper in the tab corners
  (Lessons L5).
- **Pad order** (Module Standard 3.3): a **GND pad after every 8 signal pads**, so every signal has a nearby return;
  analog grouped; power group next to pin 1's corner.
- **No TVS on edge pads** ([[ESD and TVS Protection]]); carrier rules (Module Standard 7): don't drive module pins
  before reset, ground continuous under the module.
- **Reflow twice** (Module Standard 9): peak 260 °C, SAC305; buttons and oscillators allow only 2 cycles, so no reflow
  rework once on a carrier.
- **MN-00 (MONK-STM32N6):** keep the MONK-F28386D outline and 144 pads so both modules swap on one carrier. Rev 1
  kept it again (MN-40 (b), Landon 2026-11-25), and its USB pairs leave through castellations 62/63 and 73/74 (MN-42b, MN-44).
- **Debug clips can't latch under** a module soldered to a carrier: that ruled out the legged Tag-Connect (O-26).

## Related
- [[Reflow Soldering and Profiles]]: the second reflow
- [[ESD and TVS Protection]]
- [[Differential Pairs]]: a fast pair through edge pads
- [[PCB Stack-up]]: bottom layer GND, masked

## Check yourself
- Why can't you just route the board edge through ordinary plated holes?
- Why does a MONK have no parts on its bottom side?
- Why did MS-09 change the drill from 0.6 to 0.7 mm?
- Why a GND pad every 8 signal pads?
- Which parts limit how often a module may be reflowed, and what does that rule out?

## My notes


## Sources
- MONK Series - Module Standard v0.2, Sections 3, 6, 7, 8, 9 (MS-08, MS-09).
- MONK Series - Lessons from MONK-F28386D Rev 1, L5, D8.
- MONK-STM32N6 - Scope and Differences v0.11: MN-00, MN-40, MN-42b, MN-44, O-26.
