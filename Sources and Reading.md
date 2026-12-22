---
tags: [index, sources]
---
# Sources and Reading

Vendor documents, standards, and guides the notes cite. Examples from our own boards are written up in general terms.

| Source | What it gives | Notes |
|---|---|---|
| HW-Project-Template `LEARNINGS.md`, `CHECKLIST.md` ([public repo](https://github.com/NielsonZoltan/ai-hardware-design-template)) | Process lessons and gates | Tips, [[ERC, DRC and Netlist Checks]] |
| Chip Quik TS391SNL250 datasheet Rev 1.2 (Materials & Consumables) | SAC305 T4 paste: melting point, stencil life, storage, recommended profile | [[Solder Paste and Stencils]], [[Reflow Soldering and Profiles]] |
| TopLine BGA144T.8C-DC128D drawing 581283 Rev A (Materials & Consumables) | Dummy BGA: ball, pad, MSL-3, bake 24 h at 125 °C | [[Moisture Sensitivity Level]], [[Daisy-Chain Test Coupons]] |
| TopLine BGA24T1.0C-DC057AD drawing 510574 Rev B; Practical Components CABGA192 / CABGA36 images and netlists | Other daisy-chain dummies | Not read in detail for these notes |
| ST AN5967 Rev 6, DS14791 Rev 11, RM0486 Rev 4 (MCU) | STM32N6 hardware rules, ratings, fuses | Cited second-hand; not re-read for these notes |
| onsemi 2N7002L/D Rev 11; Rohm RUM001L02 Rev 003 (Discretes) | Gate threshold vs specified R_DS(on) | [[MOSFETs as Power Switches]] |
| TI TPS22917 SLVSDW8B; TI TPS2121 SLVSEA3F (Power) | Load switch inrush and reverse blocking; power mux switchover and current limit | [[MOSFETs as Power Switches]] |
| TI TPS745 SBVS326A (Power) | LDO θJA, soft-start, example stencil, MSL table | [[LDO vs Buck - Heat and Efficiency]] |
| Infineon S28HL/HS 002-18216 (Memory) | Flash INT# pull-up range, power-up mode | Cited second-hand |
| ST STM32N6570-DK schematic MB1939-N6570-C02, sheet 7 (MCU) | Reference octal-flash wiring and routing rules | Cited second-hand |
| IPC-2221B, IPC-2152, IPC-2141, IPC-7525, J-STD-020 / J-STD-033 | Industry standards behind several rules | **Not read**: cited only by name; numbers from them are marked general practice |
| Henry W. Ott, *Electromagnetic Compatibility Engineering* (Wiley, 2009) | Shielding and filtering | [[Shield Can and Boundary Filtering]] |
| [ST AN5967 Rev 7 §14.4.3](https://www.st.com/resource/en/application_note/an5967-getting-started-with-hardware-development-for-stm32n6-mcus-stmicroelectronics.pdf) | STM32N6 XSPI routing guidance | [[Controlled Impedance]], [[Length Matching]] |
| [TI AN-905](https://www.ti.com/lit/an/snla035/snla035.pdf) | Microstrip and stripline propagation delay | [[Controlled Impedance]] |
| [TI SLVA959B Rev B §3.1](https://www.ti.com/lit/an/slva959b/slva959b.pdf) | Via current capacity and multiple-via layout | [[Vias - Plating, Current and Cost]] |
| [IPC, The Value of IPC-2152](https://www.ipc.org/system/files/technical_resource/E7%26S22_03.pdf) | Stack-up factors in conductor temperature rise | [[Trace Current Capacity]] |
| [JLCPCB quote form](https://cart.jlcpcb.com/quote) | Order-specific via and finish options | [[Vias - Plating, Current and Cost]], [[Castellated Modules]] |
| [KiCad PCB Editor manual, Custom Design Rules](https://docs.kicad.org/master/en/pcbnew/pcbnew.html#custom_design_rules) | Targeted clearance rules | [[ERC, DRC and Netlist Checks]] |
| Andrew “bunnie” Huang, [*The Essential Guide to Electronics in Shenzhen*](https://bunniefoo.com/bunnie/essential/essential-guide-shenzhen-web.pdf), 2016 web edition, pp. 10–11, 38, and “Sealing the Deal” | Point-to-translate approach, mechanical drawings for connectors, and supplier communication | [[Elective - Shenzhen Sourcing and Supplier Mandarin]] |
| Naomi Wu, 2024 [*The New Essential Guide to Electronics in Shenzhen*](https://www.crowdsupply.com/machinery-enchantress/the-new-essential-guide-to-electronics-in-shenzhen) project page and Huang’s [edition update](https://www.crowdsupply.com/sutajio-kosagi/the-essential-guide-to-electronics-in-shenzhen/updates/revised-for-2024) | Revised Huaqiangbei maps and market locations, WeChat and digital etiquette coverage | [[Elective - Shenzhen Sourcing and Supplier Mandarin]] |
| SparkFun [Qwiic Adapter Hookup Guide](https://learn.sparkfun.com/tutorials/qwiic-adapter-hookup-guide), [Qwiic FAQ](https://www.sparkfun.com/qwiic), and [PRT-14427 product page](https://www.sparkfun.com/qwiic-cable-100mm.html) | Public adapter example, exact header part number, cable pinout and nominal length | [[Elective - Shenzhen Sourcing and Supplier Mandarin]] |
| JST [SH Connector datasheet](https://www.jst.com/wp-content/uploads/2025/06/eSH.pdf#page=3), pp. 1 and 3 | Side- and top-entry headers, ordering suffix, and PCB layout drawings | [[Elective - Shenzhen Sourcing and Supplier Mandarin]] |
