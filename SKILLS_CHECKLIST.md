# Skills Checklist: NZ Hardware

Use this to find out where you are, and to see what "done" looks like. **Take a level's test first. If you
pass, skip that level's list.** Do the reasoning without AI, because you can't review work you
couldn't have done yourself. Looking up exact values (register bits, limits, syntax) in a datasheet or manual is fine.

Each level has a **test**. Pass the test and you're at that level.

---

## Level 1: Reads a board's power and pins

You can read a schematic's power and support circuits and say why each part is there.

- [ ] Explain what a decoupling cap does and why it must be at the pin with its own ground via
- [ ] Compute an LDO's dissipation and junction temperature from V_in, V_out, I and θJA
- [ ] Explain power-good, enable, and a sequencing rule such as "may lag by ≤ 250 µs"
- [ ] Say what a pull-up does on an open-drain line and on a chip select
- [ ] Explain why a 1.8 V input must not see 3.3 V
- [ ] Name the stable MLCC dielectrics we allow (X7R, C0G) and why X5R isn't one

**Test:** an LDO makes 3.3 V from 5 V at 400 mA, its θJA is 80 °C/W and the ambient is 85 °C. Work out its power and
junction temperature on paper within 10 %. Then a flash that can run at 1.8 V needs another 150 mA: explain in three
sentences where you'd feed it from and why. Pass = numbers right (about 0.68 W and 139 °C), and you say that the LDO is
already too hot.

---

## Level 2: Designs support circuits

You can draw a correct support circuit for a part from its datasheet.

- [ ] Choose pull values from a datasheet range and as few different values as you can
- [ ] Draw a one-way reset with a Schottky and say what sets the low level
- [ ] Place TVS / ESD parts where a person or cable can touch the circuit, and pick V_RWM
- [ ] Pick a load switch, e-fuse or power mux, and say where current could flow backwards and what limits the inrush
- [ ] Use PWR_FLAG correctly and explain when one would hide a real fault
- [ ] Check a sheet: ERC 0, render reviewed, netlist diff 0

**Test:** with the datasheets only, draw an STM32N6's octal flash support circuit (CS#, RESET# from NRST, INT#, decoupling)
with values and a one-line reason for each part. Then compare it with ST's STM32N6570-DK schematic (MB1939 sheet 7).
Pass = it matches except for parts you can justify, and you can find the NRST capacitance limit and explain why it
matters.

---

## Level 3: Lays out fast and dense boards

You can plan a stack-up and a BGA escape and defend the numbers.

- [ ] Explain each layer of a 6-layer stack-up and why fast signals sit next to solid ground
- [ ] Do the via-gap arithmetic for a BGA (pitch, via, trace, clearance)
- [ ] Explain characteristic impedance, and when a trace needs controlled impedance
- [ ] Route a differential pair and a length-matched bus to stated rules
- [ ] Place series termination at the right end and say why
- [ ] Use the IPC-2221B formula and know what IPC-2152 changed

**Test:** given a 0.8 mm BGA, 0.45 mm vias and 0.125 mm clearance, compute the widest trace per gap; then explain in
your own words the octal flash rules (45–55 Ω, 1.27 mm match incl. package length, NCS ±19 mm, 33 Ω on CLK) and the reason
for each. Pass = arithmetic right, and an experienced designer or the AI teacher finds no wrong reason.

---

## Level 4: Builds and proves BGA boards

You can assemble a BGA board in-house and prove it without X-ray.

- [ ] Choose a stencil thickness from the area ratio
- [ ] Measure and tune a reflow profile on a board
- [ ] Handle MSL parts (bag, floor life, bake)
- [ ] Design a daisy-chain coupon that detects shorts as well as opens
- [ ] Write an ELN entry with Measured and Suggested kept apart

**Test:** pass [Lab 1](labs/Lab%201%20-%20BGA%20Reflow%20on%20Daisy-Chain%20Dummies.md): three boards with every chain
closed and no chain-to-chain shorts, with a logged profile, and survive the second reflow.
