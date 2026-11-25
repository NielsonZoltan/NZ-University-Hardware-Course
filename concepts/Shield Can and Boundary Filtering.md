---
tags: [concept, emc, layout]
status: seed
---
# Shield Can and Boundary Filtering

## The idea
A **shield can** is a small metal box (a frame soldered to the board, plus a lid) over the noisy or sensitive part
of a board, here the MCU and its decoupling capacitors. The frame is soldered to a ring of ground pads stitched to
the ground plane with vias, so the can, the ring and the plane form a closed metal box around the circuit.

A box only shields if the wires going through its walls don't carry noise in or out. Every signal that crosses the
wall is a hole in the shield. Mik's rules for those crossings:

1. **Cross the wall on an inner layer, not the top.** On an inner layer the trace runs between ground planes
   (stripline), so it passes under the wall without a gap in the can's ground ring. The top-layer ring stays
   continuous.
2. **Filter at the wall.** Right inside the can, every incoming signal gets a **series resistor**, then a
   **capacitor to ground**: an RC low-pass filter. Noise picked up outside is shunted to ground at the entry point,
   before it reaches the MCU.

   ```
   outside            │ shield wall │            inside
   pad / trace ───────┼─────────────┼──[ R ]──┬──── MCU pin
                      │             │         │
                      │             │        [C]
                      │             │         │
                     GND ═══════════╪═══════ GND (ring + plane)
   ```

3. **Upgraded version: put the resistor *in* the wall.** Cut a small notch in the can's wall (the frame / lid
   cut-out) around each series resistor, so the wall passes over the **middle of the resistor**: one pad outside,
   one pad inside. The resistor body itself becomes the crossing. No unfiltered copper sits inside the can, and the
   capacitor goes immediately inside, next to the inner pad.

   ```
   top view                    wall with a notch
   ───────────────────┐     ┌──────────────────
                      │ [R] │      ← R straddles the wall
   ───────────────────┘  │  └──────────────────
                        [C]  inside, to GND right at the R
   ```

## Why it matters
- **Noise has two directions.** The can keeps the MCU's fast switching (clock edges, flash bus, core supply
  current) from radiating out of the board, and keeps outside fields (motor drives, power stages, radio) from
  coupling in. In a car's engine bay, next to a high-power motor drive, both matter.
- **The wires are the weak point, not the metal.** A shield with an unfiltered trace through it works like an
  antenna feed: noise rides the trace straight past the wall. The RC at the wall closes that path.
- **Corner frequency:** `f_c = 1 / (2 π R C)`. Example: 100 Ω and 1 nF give about 1.6 MHz. Signals slower than
  that pass and noise above it is shunted. The resistor also limits current into the MCU pin's protection diodes
  during ESD or transients.
- **Notches are holes too.** A slot in a shield leaks once its length gets near half a wavelength. Common rule of
  thumb: keep any opening under about λ/20 at the highest frequency you care about (1 GHz → λ = 300 mm → λ/20 =
  15 mm). A notch around one 0402 resistor (about 1–2 mm) is far below that. A notch around a whole bank of
  resistors needs more care.

## Where it doesn't fit
- **Fast signals can't take an RC.** It rounds off the edges. USB (480 Mb/s), Ethernet (RMII 50 MHz), XSPI
  (200 MHz) and SPI clocks in the MHz range need other treatment: keep them inside the can, cross on a
  controlled-impedance inner layer with ground vias on both sides, or use a common-mode choke for differential
  pairs.
- **Analog inputs:** the RC must suit the ADC. Too much R and the ADC's sampling capacitor can't charge in its
  sampling time. Check the MCU datasheet's maximum source impedance for the sampling time you use.
- **Parts count:** one R and one C per crossing. On a module with 144 edge pads, that's up to 288 extra parts.
  Filter the slow and sensitive lines (resets, enables, faults, analog, slow GPIO) and handle the fast ones
  separately.

## In our designs
- **MONK modules (Mik, 2026-11-25, under study):** a can over the MCU and its decoupling caps. Signals coming in
  from the castellations stay off the top layer, then get an RC just inside the wall, or the resistor in a wall
  notch.
- **Things to settle before layout:**
  - which nets get an RC, which stay unfiltered (fast), and which never cross the wall;
  - can height vs the carrier: the module sits flush on its castellations, so the can only adds height on top;
  - the ground-ring width and via pitch, from the can maker's recommended footprint;
  - whether the flash (U301) and the 1.8 V regulator sit inside the can too.
- Commercial frames and lids come as standard sizes. Pick one that fits the MCU and its decoupling, then lay out
  the ring from its drawing.

## Check yourself
- Why does a trace through a shield wall defeat the shield, even if the can itself is perfect?
- Why cross on an inner layer rather than the top layer?
- With R = 100 Ω, what C gives a 1 MHz corner? Would that RC be OK on a 10 MHz SPI clock? Why not?
- What does the "resistor in the wall notch" version gain over the resistor just inside the wall?
- How big may a slot in a shield get before it starts to leak at 2.4 GHz?

## My notes


## Sources
- Mik (2026-11-25): shield over the decoupling caps, inner-layer entry, series R + C to ground inside the wall,
  wall notch centred on the resistor.
- Henry W. Ott, *Electromagnetic Compatibility Engineering* (Wiley, 2009): shielding apertures and filtering at
  the shield boundary. Rule-of-thumb numbers above are general practice (Claude, not checked against a specific
  page); confirm against the can maker's application notes before layout.
