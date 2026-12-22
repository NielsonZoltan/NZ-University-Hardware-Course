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
- **Our module edge:** 1.27 mm pitch; each position is two plated holes at right angles to the edge,
  joined by one pad on both layers. The outer hole is cut by the edge (the castellation); the inner hole stays whole
  for a 1.27 mm header or a wire.
- **0.7 mm drill, 1.1 mm pad**: common 1.27 mm headers have 0.40 mm square pins (0.57 mm across corners); at 0.6 mm
  they jam.
- **Fab:** the example uses the JLCPCB castellated option and ENIG. Check the selected process for allowed finishes
  and hole dimensions. Panel with a routed frame, tabs and mouse bites; no copper in the tab corners.
- **Pad order:** a **GND pad after every 8 signal pads**, so every signal has a nearby return; analog grouped; power
  grouped.
- **No TVS on edge pads** ([[ESD and TVS Protection]]). Carriers must not drive module pins before reset, and keep
  ground continuous under the module.
- **Reflow twice**: peak 260 °C, SAC305; some buttons and oscillators allow only 2 cycles, so no reflow rework once on a
  carrier.
- **Keep the outline and pad contract** when a new module replaces an old one, so both fit the same carrier.
- **Debug clips can't latch under** a module soldered to a carrier: that rules out legged Tag-Connect footprints.

## Related
- [[Reflow Soldering and Profiles]]: the second reflow
- [[ESD and TVS Protection]]
- [[Differential Pairs]]: a fast pair through edge pads
- [[PCB Stack-up]]: bottom layer GND, masked

## Check yourself
- Why can't you just route the board edge through ordinary plated holes?
- Why does a castellated module have no parts on its bottom side?
- Why is a 0.7 mm drill better than 0.6 mm for a 1.27 mm header?
- Why a GND pad every 8 signal pads?
- Which parts limit how often a module may be reflowed, and what does that rule out?

## My notes


## Sources
- Edge geometry, pad order and drill size: our own module rules.
- JLCPCB castellated-hole limits: check the fab's current capabilities page before ordering.
