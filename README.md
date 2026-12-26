# Odoo inventory in Excel: stock by lot and label counts

Check stock by lot at month-end and count the labels for a receipt. The examples show how two lot discrepancies can cancel out and why three partly filled sacks may need a manual count.

[Download the Excel workbook](https://github.com/asmisha/odoo-lot-examples/releases/download/v1.0/lot-checks.xlsx) and save a local copy. Both sheets start with synthetic examples. Replace the blue cells with your values and clear the blue cells on unused rows. Paste values only. Keep product references and lot numbers as text to preserve leading zeros. Each sheet has five input rows.

To get notified about new workbook releases, sign in to GitHub and select **Watch → Custom → Releases** at the top of this repository.

**Did your spreadsheet turn `00010` into `10`?** Check the raw export before adding zeros. Your catalog may already contain a different product with the code `10`. Our [six-row CSV example and Calc template](https://github.com/asmisha/csv-import-checks) show how to flag both products. Run that check on one row per product. In a lot statement, the same product can legitimately appear on several rows.

## 1. Inventory at date by lot

At the end of 31 December 2025, the warehouse reported five units each of lots `00001` and `00002` for product `00010`. Six units of `00001` shipped in January, leaving none. Three units of `00002` arrived, bringing it to seven.

1. Match the company, branch, owners, stock unit, cutoff and time zone to the statement. In the example, the branch includes `WH/Stock` and its internal sublocations. Use one stable snapshot for both Odoo exports.
2. In **Inventory → Reporting → Locations**, if available, sum **On Hand** by lot for the branch. Include reserved stock. Enter this physical quantity in **Now**.
3. In **Inventory → Reporting → Moves History**, select the product and **Done**. Filter **Date** to after the cutoff through the snapshot. Export **Reference**, **Date**, **Lot/Serial Number**, **From**, **To**, **Quantity** and **Unit**. Ask an inventory manager for the exports if your access is limited.
4. Convert quantities to the stock unit. For each lot, add moves from inside to outside to **Left** and moves from outside to inside to **Entered**. Include returns and inventory adjustments. Ignore transfers within the branch. Check lots across both exports and the statement, including those now sold out.
5. Enter the statement quantity in **Warehouse**. Leave missing figures blank. Use `0` only after confirming zero. Check one row per distinct lot.

**At close = Now + Left − Entered.** The example gives `0 + 6 − 0 = 6` and `7 + 0 − 3 = 4`. Both totals are 10, yet Odoo shows one more unit of `00001` and one fewer of `00002`. Check the original references before making adjustments.

Try clearing cell **F9**. The difference and its total disappear. Type `0` and the lot difference becomes **+6**. The sheet rounds results to six decimal places. Scope fields are notes: you filter the exports yourself. Omitted lots, restricted access and backdated entries can change the result.

## 2. Label copies by pack size

Use quantities from the completed receipt. Combine split lines per product and lot: `75 + 50 = 125 kg` for `LOT-A`. Convert units first: `60,000 g = 60 kg` for `LOT-B`.

Divide by the physical pack size and round up. For `LOT-P`, 11 kg in 10 kg sacks suggests two labels. Three partly filled sacks arrived, so **Override** is `3`. `LOT-C` has no known size and takes two manual copies. `LOT-D` is skipped with `0`. Total: **16 labels**.

Clear cell **G11** to accept the estimate (15 total), or enter `0` to skip that lot (13 total). Confirm actual pack counts when sizes vary or quantities were rounded during conversion. The workbook runs offline and leaves stock and printers untouched.

You can use and edit the workbook for your own checks. It contains no macros or external data connections. We prepared these examples with AI assistance and tested recalculation in Odoo Spreadsheet. We haven’t tested them in Microsoft Excel.

### Odoo 18: why five packs can give you six labels

In our Odoo 18 Community test, we ordered five 125 g packs. The purchase order recorded `0.625 kg` as `0.63 kg`. That put `630 g` on the receipt. Dividing by 125 gives 5.04, so the sheet rounds up to six labels.

Try this on a fresh copy of **Label copies**. Change **C9** to `g`, **D9** to `630` and **E9** to `125`. The estimate in **F9** rises to `6`. If you counted five packs, enter `5` in **G9**. The total returns to 16. Leave the stock record alone while you check the order and delivery.

The same `630 g` can also be a partial delivery against an order for ten packs. Check the physical count for that lot before you override the estimate.

## Using the same data in Odoo

Both examples work offline. We publish two paid Odoo Apps for teams that repeat these checks on Odoo.sh or their own server. Both require support for custom Python modules.

**Lot & Serial Stock Check** · [Odoo 19](https://apps.odoo.com/apps/modules/19.0/stock_lot_statement) · [Odoo 20](https://apps.odoo.com/apps/modules/20.0/stock_lot_statement)

[warehouse.csv](warehouse.csv) is the external statement for the first example. Keep the leading zeros when importing it into a spreadsheet. The module takes this CSV format and compares it with your own Odoo history. To reproduce the two differences, your test database must also have 6 units of lot `00001` and 4 of lot `00002` at the selected cutoff. Match the company, internal locations, time zone and unit before comparing.

**Lot Labels by Pack Size** · [Odoo 18](https://apps.odoo.com/apps/modules/18.0/stock_lot_pack_labels) · [Odoo 19](https://apps.odoo.com/apps/modules/19.0/stock_lot_pack_labels) · [Odoo 20](https://apps.odoo.com/apps/modules/20.0/stock_lot_pack_labels)

On a completed receipt, the module can suggest counts from the packaging recorded on the stock moves. On Odoo 18, check the **Packaging** field on the purchase order line. In the example above, the module suggested five labels when the entire rounded order line was received in one lot and the user could read that line. It suggested six for the partial delivery. Check the physical packs and edit the copies for each lot before downloading a single file of standard PDF or ZPL labels.
