# Module 01: Foundational & Basic Math Functions

This workbook covers foundational Excel math, counting, and rounding formulas using the plain `Sales`, `Employees`, and `Products` sheets.

## Worksheet Overview & What Each Tab Targets

| Tab Name | Formulas Covered | What This Sheet Targets |
| :--- | :--- | :--- |
| **`SUM`** | `SUM` | Adding a full column (`Sales!F2:F13`), summing disconnected ranges, adding a fixed constant, and building a row-by-row running total using a locked start cell (`$B$11:B11`). |
| **`AVERAGE`** | `AVERAGE` | Calculating arithmetic means across quantities, prices, and salaries, demonstrating how `0%` values are included in the average, and verifying `AVERAGE = SUM / COUNT`. |
| **`COUNT_COUNTA_COUNTBLANK`** | `COUNT`, `COUNTA`, `COUNTBLANK` | Understanding the difference between counting numbers/dates only (`COUNT`), counting all non-empty cells including text (`COUNTA`), and checking a table for empty cells (`COUNTBLANK`). |
| **`MIN_MAX`** | `MIN`, `MAX` | Finding minimum and maximum prices and dates, calculating price spread, and using `MAX(floor, ...)` and `MIN(cap, ...)` to enforce minimum and maximum discount limits. |
| **`MEDIAN_MODE`** | `MEDIAN`, `MODE.SNGL` | Finding the middle employee salary (`$51,000`) to compare against the mean (`$51,800`), finding median order size, and identifying the most frequently ordered unit price (`$5.00`). |
| **`ROUND_FAMILY`** | `ROUND`, `ROUNDUP`, `ROUNDDOWN` | Rounding net order revenue to 2 decimals, whole dollars, and nearest tens (`-1`), rounding up shipping boxes needed (`ROUNDUP`), and dropping partial loyalty points (`ROUNDDOWN`). |
| **`ABS_INT_MOD`** | `ABS`, `INT`, `MOD` | Measuring unsigned stock variance from a 50-unit target (`ABS`), and splitting order quantities into full 5-unit packs (`INT`) and loose leftover units (`MOD`). |