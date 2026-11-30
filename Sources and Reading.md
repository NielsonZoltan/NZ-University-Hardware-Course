---
tags: [index, sources]
---
# Sources and Reading

Our own documents first, then vendor documents. Repo paths are inside `Documents/Motor-Control/MONK-STM32N6-VFBGA178`
unless stated. Vendor PDFs are in the NZ Datasheets store (SharePoint `NZ-Engineering - Documents/Datasheets`).

| Source | What it gives | Notes |
|---|---|---|
| MONK-STM32N6 - Scope and Differences v0.11 (`hardware/monk/docs/`) | Decisions MN-00 … MN-45c, power design §10, open items | Most "In our designs" examples. MN-41 … MN-45c are rev 1 (2026-11-25) |
| MONK-STM32N6 - Layout Guide v0.11 (`hardware/monk/docs/`) | Stack-up, BGA escape (3.12), fast groups, keepouts, release checklist | [[PCB Stack-up]], [[BGA Fan-out and Escape Routing]], [[Length Matching]] |
| MONK-STM32N6 - Rev 1 Memory Options (`hardware/monk/docs/`) | XSPI limits, boot ROM, ST DK flash wiring (§6) | [[Schottky Diode Isolation]], [[Pull-up and Pull-down Resistors]] |
| MONK-STM32N6 - Firmware Notes (`hardware/monk/docs/`) | Hardware facts firmware must respect (fuses, reset, I/O speed) | [[I-O Voltage Domains\|I/O Voltage Domains]] |
| MONK-STM32N6 - Plaintext Schematic (`hardware/monk/docs/`) | PWR_FLAG rows, part notes | [[ERC, DRC and Netlist Checks]] |
| MONK-STM32N6 `hardware/monk/parts/RECHECK.md`, `P-01_ldo_3v3_results.md` | TPS745 θJA, 0.6 W at 85 °C criterion | [[LDO vs Buck - Heat and Efficiency]] |
| MONK-STM32N6 `infra/tools/current_check.py` (docstring) | IPC-2221B formula and constants, IPC-2152 reading | [[Trace Current Capacity]] |
| MONK Series - Module Standard v0.2 (`infra/docs/`) | Power tree, decoupling rule, castellations (MS-09), ESD policy, design rules (MS-08), manufacturing | Series-wide rules |
| MONK Series - Lessons from MONK-F28386D Rev 1 (`infra/docs/`) | Design, layout and process lessons D1–D9, L1–L5, P1–P7 | Tips |
| MONK Series - Reusable Blocks v0.1 (`infra/docs/`) | Power block with ferrite and PWR_FLAGs | [[Ferrite Beads]] |
| HW-Project-Template `LEARNINGS.md`, `CHECKLIST.md` (`Documents/HW-Project-Template`) | Process lessons and gates | Tips, [[ERC, DRC and Netlist Checks]] |
| NZ Datasheets README (index) | Which vendor documents we hold, incl. BGA dummies and paste | |
| Chip Quik TS391SNL250 datasheet Rev 1.2 (Materials & Consumables) | SAC305 T4 paste: melting point, stencil life, storage, recommended profile | [[Solder Paste and Stencils]], [[Reflow Soldering and Profiles]] |
| TopLine BGA144T.8C-DC128D drawing 581283 Rev A (Materials & Consumables) | Dummy BGA: ball, pad, MSL-3, bake 24 h at 125 °C | [[Moisture Sensitivity Level]], [[Daisy-Chain Test Coupons]] |
| TopLine BGA24T1.0C-DC057AD drawing 510574 Rev B; Practical Components CABGA192 / CABGA36 images and netlists | Other daisy-chain dummies | Not read in detail for these notes |
| ST AN5967 Rev 6, DS14791 Rev 11, RM0486 Rev 4 (MCU) | STM32N6 hardware rules, ratings, fuses | Cited **through** the scope doc; not re-read for these notes |
| TI TPS745 SBVS326A (Power) | LDO θJA, soft-start, example stencil, MSL table | Read via the repo text copy (`docs/datasheets/md/`) |
| Infineon S28HL/HS 002-18216 (Memory) | Flash INT# pull-up range, power-up mode | Cited through MN-41 / MN-45 |
| ST STM32N6570-DK schematic MB1939-N6570-C02, sheet 7 (MCU) | Reference octal-flash wiring and routing rules | Cited through Memory Options §6 |
| BGA practice plan, 2026-11-25 (Landon / Andrew, Claude's project memory) | Coupon plan: interleaved chains, row taps, Andrew's resistor ladder, second-reflow test | Not yet in a repo doc: move it there |
| IPC-2221B, IPC-2152, IPC-2141, IPC-7525, J-STD-020 / J-STD-033 | Industry standards behind several rules | **Not read**: cited only by name; numbers from them are marked general practice |
| Henry W. Ott, *Electromagnetic Compatibility Engineering* (Wiley, 2009) | Shielding and filtering | [[Shield Can and Boundary Filtering]] |
