# local-government-fleet-analysis

# Montgomery County Fleet Equipment Inventory Analysis

End-to-end data cleaning and PivotTable analysis of the Montgomery County Fleet Equipment Inventory dataset, completed as part of the **IBM Excel for Data Analysis** capstone project.

## Repository Structure

- `Montgomery_Fleet_Equipment_Inventory_FA_PART_1_START.csv` — Raw source dataset (62 rows, 4 columns)
- `Montgomery_Fleet_Equipment_Inventory_FA_PART_1_END.xlsx` — Cleaned dataset from Part 1 (53 standardized records across 13 departments)
- `Montgomery_Fleet_Equipment_Inventory_FA_PART_2_START.XLSX` — Part 2 input dataset (49 records across 12 departments, 1,582 total units)
- `Montgomery_Fleet_Equipment_Inventory_FA_PART_2_END.XLSX` — Final analysis workbook containing formatted Excel Table, summary statistics, and 3 PivotTables

## Part 1: Data Cleaning & Preparation

- Converted raw `.csv` file to `.xlsx` workbook format and adjusted column widths for visibility
- Removed 5 completely blank rows and 4 duplicate records
- Corrected spelling errors (`Rehabilitation`, `Environmental Protection`) and removed extra whitespace (`Off Road Vehicle Equipment`)
- Merged split department fields into a single `Department` column using **Flash Fill** and removed redundant columns

## Part 2: Exploratory Data Analysis & PivotTables

- **Structured Table & Summary Metrics:** Formatted the inventory dataset as an Excel Table (`Table1`) and calculated summary statistics across all 49 records:
  - **Total Equipment Count (`SUM`):** 1,582 units
  - **Average per Record (`AVERAGE`):** 32.29 units
  - **Range (`MIN` / `MAX`):** 1 to 379 units
  - **Record Count (`COUNT`):** 49 department-class entries
- **Pivot Table 1 (Department Breakdown):** Aggregated total equipment count by `Department` sorted in descending order
- **Pivot Table 2 (Department → Equipment Class Drill-Down):** Added `Equipment Class` nested beneath `Department`, expanding `Transportation` (top department with 1,221 units) while collapsing remaining departments
- **Pivot Table 3 (Equipment Class → Department Drill-Down):** Ranked fleet totals by `Equipment Class` with `Department` nested underneath, expanding `CUV` to inspect departmental distribution

## Key Analytical Findings

- **Top Department:** `Transportation` accounts for **1,221 of 1,582 units (~77.2%)**, led by Transit Buses (379), Off Road Vehicle Equipment (276), and Heavy Duty vehicles (290).
- **Leading Vehicle Classes:** `Transit Bus` (379 units), `Heavy Duty` (290 units), and `Off Road Vehicle Equipment` (283 units) make up over **60%** of the analyzed fleet.
