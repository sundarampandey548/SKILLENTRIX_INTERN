# Titan Revenue Projection

Revenue projection for Titan Company, covering FY22 actuals and a FY27 to FY30 forecast, split by business segment. All figures are in ₹ crore.

## Contents

- `OVERVIEW.md`: one-page summary of the results.
- `Titan_revenue_Projection.xlsx`: the model, on a single sheet.

## How the model works

1. **Actuals (FY22 to FY26):** revenue for jewellery, watches and wearables, eyecare, others and corporate (unallocated). Totals are in row 11.
2. **Growth rates:** year-over-year growth for each segment (rows 15 to 19) and for the total (row 21).
3. **Forecast (FY27 to FY30):** each segment grows at a fixed annual rate set in column I (I15:I19). The total is the sum of the segments.
4. **CAGR:** cell B24 is the projected CAGR (FY26 to FY30), and cell B27 is the historical CAGR (FY22 to FY26).

## Issues to fix in the workbook

- **Historical CAGR is wrong.** Cell B27 uses an exponent of 1/5, but FY22 to FY26 spans four years. The correct CAGR is 32.0%; the sheet shows 24.9%. The overview uses 32.0%.
- **Row 12 is unlabeled.** Row 12 (G12:J12) appears to be a top-down cross-check. It applies the incorrect 24.9% rate to total revenue and gives FY30 revenue of ₹2,27,674 crore, against ₹2,32,524 crore in row 11. Label it or remove it once B27 is corrected.
- **Growth rates have no source.** The inputs in I15:I19 are hard-coded with no note on their basis.
- **Generic sheet name.** The sheet is called "Sheet1." Renaming it makes the file easier to read.
