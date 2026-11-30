---
tags: [concept, layout, signal-integrity]
status: seed
---
# Differential Pairs

## The idea
A **differential pair** carries one signal on two traces driven in opposite directions: when D+ goes up, D− goes down.
The receiver looks only at the **difference** D+ − D−.

Why that helps (general practice, not checked against a source):
- Noise that couples onto both traces equally (**common-mode** noise) cancels in the difference.
- The two currents are equal and opposite, so their fields mostly cancel: less emission.
- The swing can be small, so it can be fast.

Layout rules:
- **Differential impedance** (Zdiff) is set by each trace's width, the gap between them and the stack-up. USB 2.0 uses
  90 Ω. Route the two traces together at constant spacing.
- **Match the lengths within the pair** (intra-pair skew). If one trace is longer, its edge arrives late and part of the
  signal turns into common-mode noise.
- **Few vias, solid reference plane**, no stubs. A stub is a dead-end branch; it reflects.
- **Keep pairs apart** from each other and from other fast lines.

## Why it matters
USB, Ethernet, camera and LVDS links are all differential. A pair routed as two independent traces loses most of the
benefit.

## In our designs
- **Rev 1 USB-HS** (MN-42b, MN-44): OTG1 D+/D− (balls B5/A5) to castellation pads 62/63; OTG2 (B2/A2) to pads 73/74.
  Connectors, ESD and VBUS handling on the carrier.
- **Rules** (Layout Guide 3.8 2b): each pair **90 Ω differential**, lengths matched within the pair, as few vias as
  possible, solid GND reference, the two pairs apart by **≥ 3× trace width** and away from the XSPI bus.
- **Stubs:** MN-42 first used 0 Ω jumpers to choose between a USB-C on the module and the edge pads, with "the jumper
  fork right at the BGA so the unused branch is a short stub". MN-42b dropped the fork: straight to the pads.
- **TXRTUNE resistors** (R311, R312, 200 Ω 1 %, AN5967 Rev 6 p.26) sit next to their balls: they calibrate the USB
  PHY's output impedance.
- **Crossing a shield wall:** a common-mode choke is one way to filter a differential pair without an RC
  ([[Shield Can and Boundary Filtering]]).

## Related
- [[Controlled Impedance]]
- [[Length Matching]]: within a pair and across a bus
- [[ESD and TVS Protection]]: low-capacitance parts on USB
- [[Castellated Modules]]: a fast pair leaving through edge pads

## Check yourself
- Why does common-mode noise cancel at a differential receiver?
- What two things set a pair's differential impedance on the board?
- Why match lengths *within* a pair?
- What is a stub, and why did MN-42 put the jumper fork right at the BGA?
- How far apart should the two USB pairs be on the N6 board?

## My notes


## Sources
- MONK-STM32N6 - Scope and Differences v0.11: MN-42, MN-42b, MN-44.
- MONK-STM32N6 - Layout Guide v0.11, Section 3.8 (2b).
- Common-mode cancellation and pair-routing reasoning: general practice, not checked against a source.
