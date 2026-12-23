# Pump Quote Comparison

An Excel workbook that compares four supplier quotes for two centrifugal pumps (50 m3/h at 40 m head) and recommends the best one that meets the specification.

**This is sample work. The buyer, suppliers, prices and exchange rates are invented.**

![Summary sheet showing the recommendation, supplier ranking and landed cost chart](summary.png)

## What it does

- Checks each quote against the required flow, head, material, motor rating, lead time and warranty
- Converts quotes in USD, EUR and GBP to one currency
- Adds freight and import duty to get the landed cost
- Estimates yearly electricity cost from pump and motor efficiency
- Scores compliant quotes on cost (60%), lead time (25%) and warranty (15%), then ranks them

## Result

Supplier C is the cheapest at $11,865 but fails four of six checks: head, material, motor rating and lead time. Supplier B is recommended at a landed cost of $15,073, with 8 weeks' delivery and a 24-month warranty.

## How to use it

1. Download [pump-quote-comparison.xlsx](pump-quote-comparison.xlsx).
2. Change the blue values on the **Requirement** and **Quotes** sheets.
3. The **Comparison** and **Summary** sheets update by formula. The notes on the Summary sheet are partly written for this example, so review them for your own data.

## Limits

Exchange rates, duty, electricity price and score weights are assumptions. Electricity cost is shown for information and isn't part of the score.
