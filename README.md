# local-government-fleet-analysis

# Montgomery County Fleet Equipment Inventory Analysis

Data cleaning and exploratory analysis of the Montgomery County Fleet Equipment Inventory dataset (IBM Excel for Data Analysis Final Project).

## Repository Structure
- `Montgomery_Fleet_Equipment_Inventory_FA_PART_1_START.csv` — Raw source dataset (62 rows, 4 columns)
- `Montgomery_Fleet_Equipment_Inventory_FA_PART_1_END.xlsx` — Cleaned and standardized dataset (53 records, 3 columns, 531 total equipment units)

## Part 1: Data Cleaning & Preparation (Completed)
- Converted raw `.csv` dataset to `.xlsx` workbook format
- Removed completely blank rows and exact duplicate records
- Corrected spelling errors (`Rehabilitation`, `Environmental Protection`) and standardized spacing (`Off Road Vehicle Equipment`)
- Merged split department columns into a single standardized `Department` field using Flash Fill across 13 departments

## Part 2: Data Analysis (In Progress)
- PivotTable analysis of equipment distribution across departments and equipment classes