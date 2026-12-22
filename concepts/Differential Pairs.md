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
- **USB high-speed rules we use:** each pair **90 Ω differential**, lengths matched within the pair, as few vias as
  possible, solid GND reference, pairs apart by **≥ 3× trace width** and away from fast memory buses.
- **Stubs:** if a jumper must choose between two destinations, put the fork right at the chip so the unused branch is a
  short stub. Better still, drop the fork and go straight to one destination.
- **PHY tuning resistors** (200 Ω 1 % on the STM32N6, AN5967 Rev 6 p.26) sit next to their balls: they calibrate the USB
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
- What is a stub, and where should a jumper fork sit to keep it short?
- How far apart should two USB pairs be?

## My notes


## Sources
- ST AN5967 Rev 6 p.26 (second-hand: not re-read for this note).
- Common-mode cancellation and pair-routing reasoning: general practice, not checked against a source.
