# Enterprise MIS & Operations Management System

A portfolio project demonstrating advanced Excel and Google Sheets skills through a fictional distribution company's operational data.

## Dataset
- 2,000 orders
- 2,000 payment records
- 500 inventory snapshots (5 branches x 100 products)
- 100 customers, 100 products, 30 employees, 5 branches

All data is synthetic and for demonstration only.

## Workbook
Open `workbook/Enterprise_MIS_Starter.xlsx`. Source datasets are also provided individually in `data/`.

## Compatibility
The workbook targets Microsoft Excel 365 / Excel 2021+ and Google Sheets. XLOOKUP, FILTER, UNIQUE, SORT and LET availability can vary by spreadsheet version and import behavior. Check formulas after importing to Google Sheets.

## Current stage
Step 1: data architecture and starter formula engine.
Next: formula-driven operational reports, data-quality exceptions, KPI dashboard, test cases and documentation.

## Formula governance
Source transaction sheets should be treated as raw data. Add calculated columns and reporting logic in dedicated analysis sheets. Do not manually overwrite formula outputs.

## Business controls included in later phases
Duplicate order detection, payment reconciliation, overdue invoice ageing, reorder alerts, delivery SLA, branch performance and management KPIs.
