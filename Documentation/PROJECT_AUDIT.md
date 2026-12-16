# Project Audit — Finance Dashboard | Power BI

## 1. Executive Summary

The Finance Dashboard is an interactive financial analytics project developed using Microsoft Power BI.

The project uses a custom-generated synthetic Indian financial dataset covering January 2022 to December 2025 (48 months).

It organizes financial information into four categories: Income, Expense, Savings, and Target. The dashboard provides visual summaries and interactive filtering to explore financial data over time.

This document records the current project architecture, dataset characteristics, data preparation workflow, dashboard functionality, and known limitations.

---

## 2. Repository Architecture

### Current Directory Structure

```text
Finance-Dashboard-PowerBi/
│
├── Dashboard/
│   └── finance_dashboard.pbix
│
├── Data/
│   └── financial_data.xlsx
│
├── Documentation/
│   ├── PROJECT_AUDIT.md
│   └── Steps.md
│
├── Resources/
│   └── Background.png
│
├── Screenshots/
│   ├── Finance Dashboard.png
│   ├── Expenses Plot.png
│   └── Savings plot.png
│
└── README.md
```

### Directory Responsibilities

| Directory | Purpose |
|---|---|
| Dashboard | Stores the Power BI report |
| Data | Stores the Excel source dataset |
| Documentation | Contains project audit and development steps |
| Resources | Contains dashboard design assets |
| Screenshots | Contains dashboard and visualization previews |

---

## 3. Dataset Audit

### Dataset Information

| Attribute | Details |
|---|---|
| File | financial_data.xlsx |
| Format | Excel (.xlsx) |
| Dataset type | Synthetic / fictional |
| Geographic context | India |
| Reporting period | January 2022 – December 2025 |
| Duration | 48 months |
| Main categories | Income, Expense, Savings, Target |

The dataset was generated specifically for this project. It does not contain actual household financial records or official government statistics.

### Dataset Structure

The original Excel file uses a wide format containing:

- `Type` — main financial category.
- `Component` — individual financial component.
- Monthly date columns — financial values for each reporting month.

### Financial Categories

| Category | Components |
|---|---|
| Income | Salary, Freelancing |
| Expense | House Rent, Groceries & Food, Health, EMIs, Leisure, Shopping, Travel, Other |
| Savings | Mutual Funds, Emergency Fund, Fixed Deposit, Liquid Cash |
| Target | Savings |

### Data Transformation

Power Query converts the wide-format dataset into a long-format analytical table.

The transformation includes:

1. Promoting the first row to column headers.
2. Assigning text types to `Type` and `Component`.
3. Assigning numeric types to monthly value columns.
4. Unpivoting all monthly columns while retaining the category columns.
5. Renaming `Attribute` to `Date`.
6. Assigning appropriate date and numeric types.
7. Loading the transformed data into Power BI.

### Expected Analytical Table

| Column | Description |
|---|---|
| Type | Financial category |
| Component | Financial component |
| Date | Reporting month |
| Value | Financial value |

---

## 4. Dashboard Functionality

The dashboard is designed to provide an interactive overview of financial information.

### Main Analytical Areas

- Income analysis.
- Expense analysis.
- Savings analysis.
- Financial target tracking.
- Monthly financial trends.
- Year-based filtering.

### Documented Visualizations

The project includes screenshots for:

1. Main Finance Dashboard.
2. Expense Analysis.
3. Savings Analysis.

The report uses Power BI visualizations and filters to support financial data exploration.

Detailed KPI definitions, DAX measure inventories, and report-page specifications should be added after inspecting the current PBIX file.

---

## 5. Technology Stack

| Technology | Purpose |
|---|---|
| Microsoft Power BI Desktop | Dashboard development |
| Power Query | Data preparation and transformation |
| Microsoft Excel | Dataset storage |
| Git | Version control |
| GitHub | Repository hosting |

---

## 6. Visual Design

The dashboard uses a warm, minimal visual theme.

### Color Palette

| Element | Color |
|---|---|
| Primary background | `#FFFAF2` |
| Bronze accent | `#8F713E` |

The design emphasizes readability, consistent formatting, balanced spacing, and a unified appearance across visualizations.

The dashboard background asset is stored in `Resources/Background.png`.

---

## 7. Validation and Verification

### Verified Project Information

- [x] Power BI report file is present.
- [x] Excel dataset is present.
- [x] Dataset reporting period is January 2022 to December 2025.
- [x] Dataset uses four main financial categories.
- [x] Power Query transformation supports dynamic monthly columns.
- [x] Monthly columns are unpivoted into a date-value structure.
- [x] Updated dashboard visuals display the replacement dataset.
- [x] Dashboard screenshots are available.
- [x] Documentation is organized separately from application files.

### Additional Verification Recommended

- [ ] Confirm all DAX measures in the current PBIX.
- [ ] Verify KPI calculations against the source data.
- [ ] Test all slicers and visual interactions.
- [ ] Verify chronological sorting of monthly labels.
- [ ] Test data refresh after reopening the PBIX.
- [ ] Confirm that all visuals respond correctly to year selection.

---

## 8. Known Limitations

### Dataset Limitations

1. The dataset is synthetic and fictional.
2. It does not represent actual Indian household financial records.
3. It is not suitable for population-level statistical analysis.
4. Financial values should not be interpreted as official economic indicators.
5. It should not be used for real-world financial decision-making.

### Dashboard Limitations

1. Analysis is limited to the categories and components included in the dataset.
2. The report does not provide verified real-world financial benchmarks.
3. Additional KPI and trend calculations require validation before being documented.
4. The current project is primarily intended for financial visualization and demonstration.

---

## 9. Future Improvements

Potential enhancements include:

- Additional financial KPIs.
- Month-over-month and year-over-year comparisons.
- Target-versus-actual analysis.
- Additional financial trend visualizations.
- Improved tooltip and interactive filtering.
- Further refinements to the dashboard design.

These are possible future improvements and are not claims about existing features.

---

## 10. Data and Licensing Notes

The Excel dataset is custom-generated synthetic data created for demonstration and dashboard development.

No external government survey or official statistical dataset is used as the source of the current financial values.

The licensing terms for the dashboard, documentation, and dataset should be finalized before public distribution.

---

## 11. Conclusion

The current Finance Dashboard repository contains the Power BI report, its synthetic Excel dataset, visual resources, screenshots, and supporting documentation.

The project provides an interactive environment for exploring financial categories and monthly trends across a four-year reporting period.

This audit serves as a technical reference for the current repository and provides a foundation for future maintenance and enhancements.