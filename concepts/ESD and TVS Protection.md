---
tags: [concept, protection, emc]
status: seed
---
# ESD and TVS Protection

## The idea
**ESD** (electrostatic discharge) is the spark from a charged person or cable touching a pin: thousands of volts for a
few nanoseconds. Chip pins have small internal protection diodes, but they're sized for handling in a factory, not for
a connector in the field. (general practice, not checked against a source)

A **TVS diode** (transient voltage suppressor) sits from the signal or supply to ground. Below its **working voltage**
(V_RWM, the highest voltage it ignores) it does nothing. Above it, it conducts hard and **clamps** the spike, steering
the energy to ground before it reaches the chip. **ESD arrays** are several small TVS channels in one package, for data
lines.

What to choose by (general practice, not checked against a source):
- **V_RWM** just above the normal signal or rail voltage.
- **Clamping voltage**: lower protects better.
- **Capacitance**: every TVS adds some. Fine on a slow line, harmful on a fast clock, USB or an ADC input.
- **Placement**: right at the connector, with a short path to ground. The spike must reach the TVS before it reaches
  anything else.

## Why it matters
ESD damage is often partial: the part works but leaks or fails months later. And protection placed in the wrong spot
does little, because the spike takes the shortest path.

## In our designs
- **MONK ESD policy** (Module Standard 6, pattern P6): TVS **where a person or cable can touch the circuit**: the debug
  header and VIN. **None on the edge pads**: they go to a carrier, not the outside world, and TVS capacitance would load
  fast clocks and ADC inputs. Carriers protect their own external connectors (carrier rule 3, Module Standard 7).
- **Debug header:** MONK-STM32N6 D401 (TPD4E1U06, 4 channels) guards TMS/SWDIO, TCK/SWCLK, TDO/SWO and TDI, placed
  ≤ 5 mm from J401 with its GND via at pin 2 (Layout Guide 3.9; MN-28).
- **USB:** first planned as a USBLC6-2SC6Y on the module (MN-42), then moved to the carrier at the connector when the
  USB pairs went straight to the castellations (MN-42b).
- **VIN:** series block D101 = SMAJ5.0A, V_RWM 5.0 V, which is one of the limits that fixes VIN at 5.0 V ± 5 %
  (Module Standard 2). The series has no reverse-polarity protection (MC-16): reversed VIN forward-biases the TVS; a
  current-limited supply survives, an unlimited one doesn't.
- **Placement lesson** (HW-Project-Template LEARNINGS §4): "ESD array channel assignment is a placement decision too":
  an array guarding two connector pins 13 mm apart can't sit next to both. Assign channels so each array's pins are
  adjacent on the connector.

## Related
- [[Castellated Modules]]: why the module edge has no TVS
- [[Differential Pairs]]: USB ESD parts must be low-capacitance
- [[Shield Can and Boundary Filtering]]: the series R also limits current into pin diodes

## Check yourself
- What does V_RWM mean, and how do you pick it?
- Why doesn't a MONK module put TVS diodes on its 144 edge pads?
- Why does a TVS on a USB line have to be a low-capacitance type?
- An ESD array 25 mm from its connector: what's wrong?
- What happens to D101 if someone wires VIN backwards?

## My notes


## Sources
- MONK Series - Module Standard v0.2, Sections 2, 6 and 7.
- MONK-STM32N6 - Layout Guide v0.11, Section 3.9; Scope and Differences v0.11, MN-28, MN-42, MN-42b.
- HW-Project-Template LEARNINGS.md, Section 4 (ESD channel assignment).
- ESD mechanism and TVS selection parameters: general practice, not checked against a source.
