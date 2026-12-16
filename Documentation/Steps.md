# Finance Dashboard — Development Steps

## 1. Project Overview

The Finance Dashboard is an interactive financial analytics project developed using Microsoft Power BI.

It uses a custom-generated synthetic Indian financial dataset covering **January 2022 to December 2025** (48 months).

The dashboard organizes financial information into four categories:

- Income
- Expenses
- Savings
- Targets

This document describes the data preparation, transformation, dashboard development, and validation workflow.

---

## 2. Dataset Preparation

### 2.1 Source Dataset

The source file is:

`Data/financial_data.xlsx`

The dataset contains monthly financial values in a wide tabular format.

### 2.2 Source Data Structure

| Column | Description |
|---|---|
| Type | Main financial category |
| Component | Individual financial component |
| Monthly date columns | Financial values for each reporting month |

The four financial categories are:

| Type | Example Components |
|---|---|
| Income | Salary, Freelancing |
| Expense | House Rent, Groceries & Food, Health, EMIs, Leisure, Shopping, Travel, Other |
| Savings | Mutual Funds, Emergency Fund, Fixed Deposit, Liquid Cash |
| Target | Savings |

All values are fictional and generated for demonstration purposes.

### 2.3 Data Transformation in Power Query

The monthly columns need to be converted into rows so that Power BI can analyze the data over time.

The transformation process is:

1. Import `financial_data.xlsx` into Power BI Desktop.
2. Open the Power Query Editor using **Transform Data**.
3. Promote the first row to headers.
4. Assign text data types to `Type` and `Component`.
5. Convert the monthly columns to numeric data types.
6. Select `Type` and `Component` and use **Unpivot Other Columns**.
7. Rename the resulting columns:
   - `Attribute` to `Date`
   - `Value` remains `Value`.
8. Set `Date` to the Date data type.
9. Set `Value` to the appropriate numeric data type.
10. Select **Close & Apply** to load the transformed data.

### 2.4 Dynamic Monthly Column Data Types

To avoid hardcoding individual monthly column names, the following Power Query M expression can be used after the `Promoted Headers` step:

```powerquery
= Table.TransformColumnTypes(
    #"Promoted Headers",
    {
        {"Type", type text},
        {"Component", type text}
    } &
    List.Transform(
        List.Skip(Table.ColumnNames(#"Promoted Headers"), 2),
        each {_, type number}
    )
)
```

This assigns text types to the first two columns and numeric types to the remaining monthly columns.

### 2.5 Expected Transformed Structure

After unpivoting, the resulting table should have four columns:

| Column | Data Type | Description |
|---|---|---|
| Type | Text | Financial category |
| Component | Text | Financial subcategory |
| Date | Date | Reporting month |
| Value | Numeric | Financial amount or target value |

The transformed table is used as the primary data source for the dashboard.

---

## 3. Dashboard Development

### 3.1 Financial Overview

The main dashboard provides an overview of the financial dataset.

Its purpose is to make the major financial categories accessible through summary cards, filters, and visualizations.

### 3.2 Year Selection

A year-based slicer allows users to filter financial information by reporting year.

The available reporting years are:

- 2022
- 2023
- 2024
- 2025

The slicer can be formatted using horizontal buttons, rounded shapes, and the dashboard's visual theme.

### 3.3 Expense Analysis

A donut chart is used to represent the distribution of expenses across individual components.

This allows users to examine the contribution of different expense categories.

### 3.4 Savings Analysis

A separate donut chart represents the distribution of savings across components such as:

- Mutual Funds
- Emergency Fund
- Fixed Deposit
- Liquid Cash

This visualization helps users explore the composition of the savings category.

### 3.5 Financial Trends

Time-based visualizations can be used to examine changes in income, expenses, and savings across the reporting period.

The reporting date field provides the monthly time dimension.

---

## 4. Data Model and Measures

Power BI measures can be used to calculate financial summaries from the transformed dataset.

The following are reference DAX definitions from the earlier dashboard development documentation. They should only be retained in the PBIX if the corresponding measures are present and verified.

### 4.1 Total Value

```dax
Total_Value = SUM('Dataset'[Value])
```

Calculates the sum of values in the current filter context.

### 4.2 Income

```dax
Income =
CALCULATE(
    [Total_Value],
    'Dataset'[Type] = "Income"
)
```

Calculates the total income.

### 4.3 Savings

```dax
Savings =
CALCULATE(
    [Total_Value],
    'Dataset'[Type] = "Savings"
)
```

Calculates the total savings.

### 4.4 Expenses

```dax
Expenses =
CALCULATE(
    [Total_Value],
    'Dataset'[Type] = "Expense"
)
```

Calculates the total expenses.

### 4.5 Savings Percentage

```dax
Saving% = DIVIDE([Savings], [Income], 0)
```

Calculates the ratio of savings to income.

The result can be formatted as a percentage.

**Important:** These definitions are reference calculations, not a verified inventory of measures in the current PBIX file. Confirm the actual measure names and formulas before using them in the final project audit.

---

## 5. Date Analysis

The transformed `Date` column provides the monthly reporting dimension.

Year and month fields can be created for filtering and grouping.

Example calculated columns:

```dax
Year = YEAR('Dataset'[Date])
```

```dax
Month-yr = FORMAT('Dataset'[Date], "MMM-yy")
```

For chronological sorting, use a separate month-start date or numeric year-month sort column rather than relying on alphabetical month labels.

---

## 6. Visual Design

The dashboard uses a warm, minimal visual theme.

### Color Palette

| Element | Hex Color |
|---|---|
| Background | `#FFFAF2` |
| Bronze accent | `#8F713E` |

The visual design emphasizes:

- Consistent chart colors.
- Readable labels.
- Clear visual hierarchy.
- Consistent backgrounds.
- Balanced spacing.
- Rounded visual elements where appropriate.

The background resource is stored in:

`Resources/Background.png`

---

## 7. Dashboard Validation

After preparing the data and updating the report, verify the following:

1. The Excel source file is accessible.
2. Power Query completes without errors.
3. The transformed table contains `Type`, `Component`, `Date`, and `Value`.
4. The reporting period covers January 2022 through December 2025.
5. The year slicer contains the four reporting years.
6. Expense visualizations display the correct expense components.
7. Savings visualizations display the correct savings components.
8. Dashboard cards and charts respond correctly to filters.
9. No visuals display unexpected blank values.
10. The PBIX file is saved with the updated dataset.

---

## 8. Saving and Sharing

Save the Power BI report as:

`Dashboard/finance_dashboard.pbix`

The Excel source dataset should remain in:

`Data/financial_data.xlsx`

When opening the project on another computer, verify the Excel source path in Power BI and update it if necessary.

---

## 9. Dataset Disclaimer

The dataset is synthetic and fictional. It was generated for dashboard development, visualization, and demonstration.

It does not represent actual household financial records, verified market information, or official Indian financial statistics.

The dashboard is an educational and analytical demonstration and should not be used as a source for real-world financial decisions.

---

## 10. Future Improvements

Potential future enhancements include:

- Additional financial summary measures.
- Month-over-month and year-over-year comparisons.
- Target-versus-actual analysis.
- Additional trend visualizations.
- Improved tooltip and filter interactions.
- Further refinement of dashboard presentation.

These items represent possible future development and are not necessarily part of the current implementation.