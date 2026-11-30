# 00. Master Dataset

This workbook serves as the single, clean starting dataset used across all Excel formula practice modules. It is intentionally kept plain (no pre-applied filters, color scales, or complex links) so learners can focus purely on how each formula works from the ground up.

## Worksheet Overview & Target Purpose

| Sheet Name | Rows | Columns | What This Sheet Targets |
| :--- | :--- | :--- | :--- |
| **`Sales`** | 12 | `Order_ID`, `Order_Date`, `Item`, `Category`, `Region`, `Quantity`, `Unit_Price`, `Discount` | **Core Transaction & Aggregation Practice:** Used for basic math (`SUM`, `AVERAGE`, `MIN`, `MAX`, `ROUND`), conditional logic (`IF`, `IFS`, `AND/OR`), conditional aggregation (`SUMIFS`, `COUNTIFS`, `AVERAGEIFS`), and date extraction (`YEAR`, `MONTH`, `WEEKDAY`). |
| **`Employees`** | 10 | `Emp_ID`, `Name`, `Department`, `Hire_Date`, `Salary`, `Bonus_Pct` | **HR, Compensation & Date Tenure Practice:** Kept independent from `Sales` in early modules so beginners can practice `MEDIAN` vs. `AVERAGE` salary analysis, bonus tier logic, text splitting (`LEFT`, `RIGHT`, `TEXTSPLIT`), and tenure calculations (`DATEDIF`, `EDATE`, `EOMONTH`) without relational lookup complexity. |
| **`Products`** | 7 | `Product_ID`, `Item`, `Category`, `Unit_Cost`, `Selling_Price`, `Stock` | **Inventory & Lookup Practice:** Used for profit margin arithmetic, absolute reorder variance (`ABS`), and later introduced as a lookup reference table (`VLOOKUP`, `XLOOKUP`, `INDEX/MATCH`) once learners progress beyond single-sheet formulas. |

## Progression Philosophy
1. **Beginner Modules (01–04):** Work on single, standalone sheets without cross-table joins, filters, or conditional formatting.
2. **Intermediate Modules (05–06):** Connect `Sales` and `Products` together using conditional aggregations and lookup formulas.
3. **Advanced Modules (07–09):** Introduce dynamic arrays, filtering, financial modeling, and error-auditing techniques.