---
tags: [elective, sourcing, mandarin]
---
# Elective — Shenzhen Sourcing and Supplier Mandarin

Source connectors and cables for a 50-board Qwiic pilot. Draft a WeChat request for quote (RFQ) for two fictional Huaqiangbei suppliers, pick a supplier for samples, and specify what must pass before you release the pilot order. Allow about 45 minutes. This is a paper exercise with mock quotes.

## Read first

Huang’s original guide uses written terms you can point to and recommends bringing a drawing or physical sample for connectors. Read pp. 10–11 and 38, then skim “Sealing the Deal.” [Andrew “bunnie” Huang, *The Essential Guide to Electronics in Shenzhen* (2016 web edition)](https://bunniefoo.com/bunnie/essential/essential-guide-shenzhen-web.pdf)

For Huaqiangbei market locations and WeChat context, see the public materials for Naomi Wu’s 2024 update, which describe revised maps and guidance on WeChat and digital etiquette. In this exercise, carry the same drawing-led approach into chat. Send a short introduction, one numbered BOM, and the drawing with the mating direction marked. Ask the supplier to confirm the offered part number in the chat. [2024 edition project page](https://www.crowdsupply.com/machinery-enchantress/the-new-essential-guide-to-electronics-in-shenzhen) · [Huang’s edition update](https://www.crowdsupply.com/sutajio-kosagi/the-essential-guide-to-electronics-in-shenzhen/updates/revised-for-2024)

## Example BOM

This sourcing excerpt takes the two board connectors from the public SparkFun Qwiic Adapter example and adds a cable for each pilot kit. The pilot enclosure in this exercise has side access only. The cable must plug in parallel to the PCB with the lid installed. Use the JST SH datasheet’s *Header* and *PC board layout* drawings to check fit. [SparkFun Qwiic Adapter Hookup Guide](https://learn.sparkfun.com/tutorials/qwiic-adapter-hookup-guide) · [SparkFun Qwiic FAQ](https://www.sparkfun.com/qwiic) · [SparkFun cable PRT-14427](https://www.sparkfun.com/qwiic-cable-100mm.html) · [JST SH datasheet, pp. 1 and 3](https://www.jst.com/wp-content/uploads/2025/06/eSH.pdf#page=3)

| Line | Manufacturer and exact part number | Description | Per kit | Samples | Pilot for 50 kits |
|---|---|---|---:|---:|---:|
| 01 | JST `SM04B-SRSS-TB(LF)(SN)` | 4-position, 1.0 mm pitch, side-entry SMT header | 2 | 5 pcs | 100 pcs |
| 02 | SparkFun `PRT-14427` | 100 mm, 4-conductor Qwiic cable assembly | 1 | 5 pcs | 50 pcs |

Samples are a separate order. Both sample lines must ship within **5 business days** of the sample order. Both pilot lines must ship within **10 business days** of sample sign-off and pilot order. Compare tax-inclusive prices and courier fees to the same Shenzhen address.

## 1. Write the RFQ

Write a short WeChat message in English and simplified Chinese using the same numbered BOM in both versions. Ask for stock, unit price in CNY, minimum order quantity (MOQ), time to dispatch for each order, courier fee, and a readable packaging-label photo for traceability. State that substitutions require written approval. Ask the supplier to list any proposed alternate separately with its full manufacturer part number and drawing.

| What you need to say or check | Mandarin you can use |
|---|---|
| Quote the complete part number, including suffixes | 请按完整料号（含后缀）报价。 *qǐng àn wánzhěng liàohào (hán hòuzhuì) bàojià* |
| Five samples of each item | 每项各 5 件样品。 *měi xiàng gè wǔ jiàn yàngpǐn* |
| Check stock, unit price and MOQ | 请确认库存、单价和最小起订量。 *qǐng quèrèn kùcún, dānjià hé zuìxiǎo qǐdìngliàng* |
| How many business days from order to dispatch? | 下单后几个工作日可以发货？ *xiàdān hòu jǐ ge gōngzuòrì kěyǐ fāhuò?* |
| Clarify what the quoted lead time means | 请确认交期是指发货还是到货。 *qǐng quèrèn jiāoqī shì zhǐ fāhuò háishi dàohuò* |
| List the alternate separately and wait for written approval | 请单独列出替代料，未经书面批准请勿替换。 *qǐng dāndú lièchū tìdàiliào, wèijīng shūmiàn pīzhǔn qǐng wù tìhuàn* |

## 2. Compare the replies and decide on the substitution

**Supplier A**

> 01 是 JST SM04B-SRSS-TB(LF)(SN)，02 是 SparkFun PRT-14427。两项样品各 5 件有现货。01 含税 1.60 元/件，02 含税 7.00 元/件，样品和试产同价。试产起订量分别为 100 件和 50 件。样品下单后 3 个工作日内发货，样品确认并下试产单后 8 个工作日内发货。深圳运费样品单 15 元，试产单 25 元。可以发原包装标签照片。

**Supplier B**

> 01 原料号没现货，预计试产单确认后 15 个工作日可发，价格待确认。建议换成 JST BM04B-SRSS-TB(LF)(SN)，同样是 4 针、1.0 毫米间距，含税 1.10 元/件，试产 200 件起订。02 是 SparkFun PRT-14427，含税 6.00 元/件，试产 50 件起订。替代连接器和线缆可以各寄 5 件样品，单价同上，下单后 1 个工作日内发货。用替代料的话，样品确认并下试产单后 3 个工作日内发货。深圳运费样品单 12 元，试产单 18 元。可以发包装标签照片。

Extract what each supplier is actually offering. Compare exact part numbers, sample and pilot dispatch windows, MOQs, and the total for each order with courier fees. Use the billable quantities implied by each MOQ. Mark any unavailable price or unconfirmed information. Check the two JST drawings against the enclosure constraint. Write a one-sentence approval or rejection with the evidence, then say whose samples you would request and what you would confirm first.

## 3. Write an incoming sample inspection plan

For the supplier you choose, specify how many pieces you will check, what you will compare them with, how you will test fit and continuity, and what a pass looks like. Include how you will identify and record the shipment and what happens if any unit fails.

## Done when

Pass when all four checks are met.

- [ ] Both RFQ versions preserve the exact part numbers and both quantity tiers, request comparable commercial terms and explicit dispatch timing, and require written substitution approval.
- [ ] The comparison identifies the part actually offered, calculates the sample and pilot costs at the quoted MOQs, and checks both dispatch windows.
- [ ] The substitution decision cites the JST drawings and the side-access constraint, and names the sample order you would pursue.
- [ ] The inspection plan defines sample count, identity and traceability checks, physical fit and electrical checks, acceptance criteria, and what to do with a failed lot.

## Sample answer

<details>
<summary>Open after drafting your own answer</summary>

### RFQ

> Hello, please quote the following for a Qwiic pilot. Quantities are separate orders for samples and pilot production.
>
> 您好，我们要做一批 Qwiic 试产，请按以下清单报价。样品和试产分开下单。
>
> 01 JST SM04B-SRSS-TB(LF)(SN) — 5 sample pcs, 100 pilot pcs / 样品 5 件，试产 100 件。
>
> 02 SparkFun PRT-14427 — 5 sample pcs, 50 pilot pcs / 样品 5 件，试产 50 件。
>
> For each line and order, please confirm stock, tax-inclusive unit price in CNY, MOQ, business days to dispatch, and courier fee to our Shenzhen address. Can you dispatch samples within 5 business days of the sample order and the pilot within 10 business days of sample approval and pilot order? Please send readable original packaging-label photos. Quote the exact part numbers above. If you propose an alternate, list its manufacturer, full part number, and drawing separately. Please get our written approval before substituting. The attached drawing marks the required side-entry direction.
>
> 请分别确认每项物料在样品单和试产单的库存、含税人民币单价、最小起订量和发货所需的工作日，并分别注明寄到深圳的运费。样品下单后能在 5 个工作日内发货吗？样品确认并下试产单后能在 10 个工作日内发货吗？请发清晰的原包装标签照片。请按以上完整料号报价。如有替代料，请单独提供厂家、完整料号和图纸。未经我方书面批准，请勿替换。附件图纸标出了要求的侧插方向。

### Quote comparison and decision

| Offer | Samples including courier | Pilot including courier | Dispatch and fit |
|---|---:|---:|---|
| A, both exact parts | 5 × 1.60 + 5 × 7.00 + 15 = **CNY 58.00** | 100 × 1.60 + 50 × 7.00 + 25 = **CNY 535.00** | 3 and 8 business days. Meets both windows. |
| B, alternate header and exact cable | 5 × 1.10 + 5 × 6.00 + 12 = **CNY 47.50** | 200 × 1.10 + 50 × 6.00 + 18 = **CNY 538.00** | 1 and 3 business days with the alternate. Buys 100 extra headers. |
| B, original header | No original header sample quoted | Original header price and MOQ unconfirmed | Estimated 15 business days for the pilot header, beyond the 10-day window. |

Reject JST `BM04B-SRSS-TB(LF)(SN)`. The four-position row in the JST SH header drawing identifies BM04B as top-entry and SM04B as side-entry. Top entry would require clearance above the PCB for inserting the cable with the lid in place. Request samples of both exact parts from A after checking the original labels against the RFQ and getting the dispatch windows and exact parts reconfirmed in writing.

### Incoming sample inspection plan

| Check | Method and acceptance |
|---|---|
| Identity and condition | Count all 5 headers and 5 cables. Match both packaging labels to the approved order, including the JST suffix. Photograph the labels, record the supplier, quote/order ID, receipt date, and available lot or date codes, and assign each sample an ID. Hold the shipment if identity is unclear or a part has damaged housing, bent contacts, or damaged cable insulation. |
| Header fit and mating | Check all 5 headers on a representative PCB or coupon against the JST side-entry drawing, including 4 positions, 1.0 mm pitch, pin-1 orientation, and alignment of the contacts and mounting tabs to the pads. Mount a sample for the enclosure check. With the lid in place, verify that a known-good cable can seat and be removed through the side opening without fouling the enclosure. |
| Cable fit and wiring | Check all 5 against a known-good PRT-14427 for connector keying and nominal 100 mm length. Verify that each end seats in a known-good header and that the cable routes without pinching. Using unpowered breakout fixtures and a multimeter, verify continuity for GND, 3.3 V, SDA, and SCL to the same signal at the far end and isolation between each pair of signals. Use the SparkFun pinout and connector orientation to identify the contacts. |
| Disposition | Record results by sample ID. Pass the sample lot only if every applicable check passes. For any failure, hold the sample lot and pilot order, send the supplier the failed check and photos or readings, and inspect replacement samples before release. After sign-off, put the exact approved part numbers and the written substitution requirement on the pilot order. |

</details>

See [[Sources and Reading]] for the reference record.
