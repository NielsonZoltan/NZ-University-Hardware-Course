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
- **Our ESD policy:** TVS **where a person or cable can touch the circuit**: the debug header and the supply input.
  **None on a module's edge pads**: they go to a carrier, not the outside world, and TVS capacitance would load fast
  clocks and ADC inputs. Carriers protect their own external connectors.
- **Debug header:** a 4-channel array (e.g. TPD4E1U06) guards the SWD/JTAG lines, within 5 mm of the header, with its GND
  via at its ground pin.
- **USB:** a low-capacitance array at the connector, not at the MCU.
- **Supply input:** a 5 V TVS such as SMAJ5.0A has V_RWM 5.0 V, which also limits how far above 5 V the input may sit. A TVS
  isn't reverse-polarity protection: a reversed supply forward-biases it. A current-limited supply survives that, an
  unlimited one doesn't.
- **Placement lesson** (HW-Project-Template LEARNINGS §4): "ESD array channel assignment is a placement decision too":
  an array guarding two connector pins 13 mm apart can't sit next to both. Assign channels so each array's pins are
  adjacent on the connector.

## Related
- [[Castellated Modules]]: why the module edge has no TVS
- [[Differential Pairs]]: USB ESD parts must be low-capacitance
- [[Shield Can and Boundary Filtering]]: the series R also limits current into pin diodes

## Check yourself
- What does V_RWM mean, and how do you pick it?
- Why doesn't a castellated module put TVS diodes on its edge pads?
- Why does a TVS on a USB line have to be a low-capacitance type?
- An ESD array 25 mm from its connector: what's wrong?
- What happens to an input TVS if someone wires the supply backwards?

## My notes


## Sources
- HW-Project-Template LEARNINGS.md, Section 4 (ESD channel assignment).
- ESD mechanism and TVS selection parameters: general practice, not checked against a source.
