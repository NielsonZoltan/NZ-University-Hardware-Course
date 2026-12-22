---
tags: [concept, power, switching]
status: seed
---
# MOSFETs as Power Switches

## The idea
A MOSFET used as a power switch connects or disconnects a load. Three facts explain almost every circuit built from one:

1. **The gate is measured against the source, not ground.** V_GS turns the channel on, so first find the source pin and
   ask what voltage it sits at.
2. **An on channel conducts both ways.** It behaves like a small resistor, R_DS(on).
3. **An off MOSFET blocks only one way.** The body diode between source and drain is always there, on or off.

When a FET circuit is confusing, mark the source, draw in the body diode, then work out V_GS in each state.

### Which FET goes where

| | N-channel, low side | P-channel, high side |
|---|---|---|
| Sits between | load and ground | supply and load |
| Source connects to | ground | the supply |
| On when the gate is | several volts **above** the source | several volts **below** the source |
| Off when the gate is | at ground | at the **supply** voltage |
| Body diode points | source to drain (up, towards the load) | drain to source (load back to supply) |

- **Low side is easy to drive, but it cuts the ground.** The load's ground pin then floats up towards the supply. Any
  signal wire to that load becomes its new ground path. Use it for LEDs, relays and motors, not for a circuit that
  talks to the rest of the board.
- **High side keeps the ground common**, so it's the normal choice for switching power to a chip or module.
- **A 3.3 V GPIO can't turn off a P-FET on a 12 V rail.** GPIO high gives V_GS = 3.3 − 12 = −8.7 V, still fully on. The
  usual fix is a pull-up from gate to source, plus a small N-FET that pulls the gate down. Check that V_GS stays inside
  its maximum when the gate is pulled to ground.
- **Add a resistor that holds the gate off**, because a GPIO floats during reset.

### Threshold is where it starts, not where it's on
V_GS(th) is the voltage where a trickle flows, often 100 to 250 µA. Pick a FET whose R_DS(on) is **specified** at or below
the gate voltage you have.

Example: the **2N7002L** has V_GS(th) of 1.0 to 2.5 V, which looks fine for a 3.3 V GPIO. But its R_DS(on) is specified
only at 5 V and 10 V. At 3.3 V the datasheet promises nothing useful, and a unit with a 2.5 V threshold may barely turn on.
The **RUM001L02** is specified down to V_GS = 1.2 V, so 3.3 V is comfortable.

### Back-powering: current through the "off" switch
When off, a single P-FET high-side switch blocks supply → load. If the load voltage rises enough above the supply to
forward-bias the body diode, the diode feeds the supply **backwards**:

```
          one FET                         two FETs, back to back
   supply ──[FET]── load            supply ──[FET]──[FET]── load
            ─|<|─                            ─|<|─  ─|>|─
   load can feed the supply         one diode always blocks
   through the diode
```

This happens when a second source is connected to the load side (USB, a battery, a programmer), or when a large
capacitor there outlives the supply. **Two FETs back to back**, with their diodes facing opposite ways, block both
directions when off. Their on-resistances add when both are on.

**The other route is through signal pins.** Cut a chip's supply while another chip still drives its input high, and
current flows through the input's protection diode into the dead chip's supply rail. The rail can sit a diode drop below
the signal: about 2.7 V from a 3.3 V line. The chip is then half alive, may not reset properly, and may draw more than the pin
is rated for. No power switch prevents this. Drive those lines low or make them inputs **before** cutting the power, or
use buffers whose inputs tolerate being unpowered (look for "I_off" or "partial power-down" in the datasheet).

### Inrush: the capacitor you forgot
An empty capacitor looks like a short circuit. Close a switch fast onto 47 µF and the current is limited only by stray
resistance: many amps for a few microseconds. The supply dips and other chips can reset.

The cure is to turn on slowly: `I = C × dV/dt`. Halve the slope and you halve the current.

While it ramps, the FET is half on, with voltage across it **and** current through it. Charging the capacitor puts about
½CV² of heat into the FET however slowly you do it. A load that draws current during the ramp adds more, and that part
grows with the ramp time. So enable the load **after** the rail is up, and check a discrete FET against its safe operating
area (SOA) graph.

### Current limit: a switch that protects
A plain FET has no idea how much current it carries. A short circuit takes whatever the supply can give. Protected
switches measure the current and react in one of two ways:

- **Regulate:** hold the current at the limit and let the output voltage fall. The FET now takes the lost voltage. A
  1.5 A limit into a dead short on 12 V is 18 W in a tiny package, so it survives only by shutting down when hot.
- **Trip:** switch off, then either stay off until reset (**latch-off**) or try again (**auto-retry**).

Auto-retry recovers by itself, but keeps re-heating a real fault. Latch-off is safer, but someone or something has to
reset it. Set the limit above the load's real peak **plus** the inrush, with the limit's own tolerance included.

### Which part to reach for

| Need | Part | What it adds |
|---|---|---|
| Turn an LED, relay or fan on and off | One N-FET, low side | nothing: add a gate pull-down, and a diode across a coil |
| Turn a rail on and off | **Load switch** | gate drive, slow turn-on, often output discharge |
| Survive a short or a bad plug-in | **E-fuse** | current limit, thermal shutdown, often over-voltage and reverse blocking |
| Choose between two supplies | **Power mux** | picks a source and blocks current between them |

Names overlap between vendors, and features differ inside each group. **Read three lines in the datasheet: reverse
current blocking, current limit, and what happens after a fault.**

For two supplies, the simplest answer is a diode from each: it can't back-feed, but it wastes its forward drop. Two
separate switches need care. If both are on, one supply feeds the other; if both are off, the load runs from its
capacitor. A mux handles that handover, and you size the capacitor for the gap: `C = I × t / ΔV`.

## Why it matters
- A board that "won't turn off", or a chip that behaves oddly after a power cycle, is often being back-powered.
- A board that resets when you enable a peripheral often has an inrush problem, not a firmware bug.
- Two supplies meeting without blocking can damage a USB port or charge a battery uncontrolled.

## In our designs
Worked examples with public parts.

- **Inrush, TPS22917 load switch.** 47 µF on a 3.6 V rail, inrush to stay under 150 mA:
  - Slope: 150 mA / 47 µF = **3.2 mV/µs**, so the rail takes about 1.1 ms to rise.
  - Its slope constant is 1900 (mV/µs)·pF, so the timing capacitor is at least 1900 / 3.2 ≈ **594 pF**. Fit the next
    standard value up.
- **Heat, same part.** At its full 2 A and 80 mΩ typical (5 V input): 2² × 0.08 = 0.32 W. At 183 °C/W that's a **59 °C
  rise**, and 160 mV lost. "2 A" on the front page doesn't mean 2 A is comfortable.
- **"Reverse blocking" has small print.** While that switch is **on**, it reacts only once about 0.5 A (typical, 1 A
  maximum) is already flowing backwards. While it's **off**, leakage is at most 1 µA. That's fine for a brief event, but it
  isn't a way to join two supplies.
- **Handover, TPS2121 power mux.** Fast switchover takes 5 µs typical. A 1 A load allowed to dip 100 mV needs
  1 A × 5 µs / 0.1 V = **50 µF** at the output, after voltage derating.

## Related
- [[MOSFET Capacitances and Gate Charge]]: what happens when you switch thousands of times a second
- [[Power Sequencing]]: which rail to switch first
- [[Decoupling Capacitors]]: the capacitance that causes the inrush
- [[Schottky Diode Isolation]]: one-way current with a diode
- [[I-O Voltage Domains|I/O Voltage Domains]]: signals between differently powered chips
- [[LDO vs Buck - Heat and Efficiency]]: the same power × thermal resistance sum

## Check yourself
- A P-FET switches a 5 V rail and its gate is driven straight from a 3.3 V GPIO. Is it off when the GPIO is high?
- The FET is off, the supply is unplugged and USB feeds the load side. Trace the current. What stops it?
- You cut power to a sensor but its rail stays at 2.6 V. Name two places to look.
- 100 µF on a 5 V rail with inrush under 200 mA: what slope, and how long is the ramp?
- A 2 A e-fuse feeds a board that needs 1.5 A, yet it trips at every power-up. What's the likely cause, and what are two fixes?
- Why is a low-side switch a poor way to turn off an I2C sensor?

## My notes


## Sources
- 2N7002L datasheet, onsemi, 2N7002L/D Rev 11, Electrical Characteristics p.2: V_GS(th), R_DS(on) test conditions.
- RUM001L02 datasheet, Rohm, Rev 003, Electrical Characteristics p.2: R_DS(on) from V_GS = 1.2 V.
- TPS22917 datasheet, TI, SLVSDW8B: section 1 (R_ON, 2 A), 7.4 (θJA), 7.5 (reverse current blocking), 9.4, and
  10.2.2.1 (the inrush example, same numbers).
- TPS2121 datasheet, TI, SLVSEA3F: section 1 (switchover time), 9.3.2 (current limiting: the output drops and the device
  heats until thermal shutdown), 9.3.4 (automatic restart).
- FET orientation, body-diode paths, back-powering through input diodes, SOA and the latch-off / auto-retry comparison:
  general practice (Claude), not checked against a specific source.
