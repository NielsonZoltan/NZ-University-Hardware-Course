---
tags: [concept, power, layout]
status: seed
---
# Decoupling Capacitors

## The idea
A chip doesn't draw a steady current. Every clock edge, it pulls a short spike of current from its supply pins. The
regulator that makes the rail is centimetres away, through thin traces and vias that have **inductance** (a property of
any wire: it resists *changes* in current). The regulator can't deliver a fast spike through that inductance, so the
voltage at the pin dips.

A **decoupling capacitor** (also called a bypass cap) is a small local store of charge right next to the pin. It
supplies the spike, then the regulator slowly tops it back up. Its job is to keep the voltage *at the pin* steady.

Three rules make it work:
1. **Close to the pin.** The cap only helps if the loop from cap → pin → ground → cap is short. A long loop has
   inductance of its own and you're back where you started.
2. **Its own ground via.** Each cap's ground pad gets its own via straight into the ground plane, so the return path
   is short too.
3. **Several sizes.** Small caps (100 nF) are close and fast. Bigger "bulk" caps (10 µF and up) hold more charge for
   slower, larger demands. (general practice, not checked against a source)

## Why it matters
- Without it, supply noise reaches every circuit on that rail: the ADC reads wrong, the clock jitters, or the chip
  resets at random.
- A cap's value on the box isn't its value in the circuit. A ceramic cap (MLCC) loses capacitance as DC voltage is put
  across it (**DC-bias derating**), and the dielectric type sets how much it drifts with temperature. X7R and C0G are
  stable types; X5R is worse at heat. (general practice, not checked against a source)
- The regulator has to stay stable with all the capacitance you hang on its output. Too much or too little can make an
  LDO oscillate. That's why you add up a rail's total.

## In our designs
- **Our rule:** the datasheet value where the datasheet gives one; otherwise 0.1 µF X7R 0402 at every supply pin. One cap
  per supply pin, at the pin, with a GND via at the cap pad. Bulk 2 × 10 µF per rail near the MCU. Check each rail's
  total against the regulator's stable range: the TPS745 LDO, for example, is stable with 0.47–220 µF.
- **X7R or C0G only, no X5R.** X5R substitutes slip in at ordering, so check the dielectric code of every substitute.
- **Follow the maker's table pin by pin.** For the STM32N6 that's AN5967 Rev 6 Table 6. Audit the schematic against it:
  a missing pair of 100 nF caps is easy to overlook, and ERC won't say anything.
- **Placement priority around a BGA:** the switching-regulator loop first, then core, reference and analog caps close to
  the body edge. The 100 nF I/O caps may sit in a second row.
- **Flash:** 100 nF per supply ball plus 4.7 µF per part, as on ST's dev kit (MB1939 sheet 7).

## Related
- [[Power Sequencing]], [[LDO vs Buck - Heat and Efficiency]]: the rails being decoupled
- [[Ferrite Beads]]: the other half of a filter on quiet rails
- [[BGA Fan-out and Escape Routing]]: why the caps can't all sit next to their balls
- [[PCB Stack-up]]: the ground plane the cap's via lands on

## Check yourself
- Why does a 100 nF cap 20 mm from the pin help much less than one 1 mm away?
- Why does each cap get its own ground via instead of sharing one?
- A 1 µF 6.3 V 0402 cap sits on a 3.3 V rail. Why might it be much less than 1 µF in the circuit?
- Why must you add up a rail's total capacitance before ordering?

## My notes


## Sources
- ST AN5967 Rev 6 Table 6; ST MB1939 sheet 7; TI TPS745 SBVS326A (second-hand: not re-read for this note).
- Loop inductance, bulk vs small caps, DC-bias and dielectric behaviour: general practice, not checked against a
  source. Check a specific part's DC-bias curve on its maker's site.
