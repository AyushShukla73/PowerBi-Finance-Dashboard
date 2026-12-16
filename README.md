# Finance Dashboard | Power BI

An interactive financial analytics dashboard built with Microsoft Power BI, featuring a custom-generated synthetic Indian financial dataset covering **January 2022 to December 2025**.

## Dashboard Preview

![Finance Dashboard](Screenshots/Finance%20Dashboard.png)

## Overview

The Finance Dashboard provides an interactive view of financial data across four years. It organizes financial information into income, expenses, savings, and targets, allowing users to explore monthly patterns and understand how different financial components change over time.

The project combines data preparation, interactive reporting, and a consistent visual design to create an accessible financial analytics experience.

## Key Features

- **Financial Overview:** Explore income, expenses, savings, and financial targets.
- **Year Selection:** Filter dashboard information across 2022, 2023, 2024, and 2025.
- **Interactive Visualizations:** Explore financial distributions through charts and visual summaries.
- **Expense Analysis:** Examine the distribution of different expense components.
- **Savings Analysis:** Review savings categories and their contributions.
- **Monthly Data:** Analyze financial trends across the 48-month reporting period.
- **Custom Visual Design:** A warm, minimal interface using cream and bronze-inspired colors.

## Dataset

The project uses a custom-generated synthetic dataset stored in:

`Data/financial_data.xlsx`

### Dataset Details

| Attribute | Description |
|---|---|
| Dataset type | Synthetic / fictional |
| Geographic context | India |
| Reporting period | January 2022 – December 2025 |
| Duration | 48 months |
| File format | Excel (.xlsx) |
| Main categories | Income, Expense, Savings, Target |

### Data Structure

The source dataset contains:

- **Type:** Financial category, such as Income, Expense, Savings, or Target.
- **Component:** Individual financial component, such as Salary, Groceries, or Mutual Funds.
- **Monthly columns:** Financial values for each month across the four-year period.

The data is transformed in Power Query to prepare it for reporting and visualization.

### Dataset Disclaimer

All financial values are fictional and generated for demonstration and dashboard development. They are not actual household financial records, verified market data, or official Indian financial statistics. The dataset should not be used to make real-world financial decisions.

## Tools and Technologies

- **Microsoft Power BI Desktop** – Dashboard development and visualization.
- **Power Query** – Data preparation and transformation.
- **Microsoft Excel** – Dataset storage and management.

## Repository Structure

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

## Getting Started

### Prerequisites

- Microsoft Power BI Desktop.
- The Excel dataset included in this repository.

Download Power BI Desktop: [Microsoft Power BI](https://www.microsoft.com/power-platform/products/power-bi/desktop)

### Installation and Usage

1. Clone or download this repository.
2. Open the `Dashboard` folder.
3. Open `finance_dashboard.pbix` using Power BI Desktop.
4. If Power BI requests the source file location, select `Data/financial_data.xlsx`.
5. Refresh the data if required.
6. Explore the dashboard using its interactive filters and visualizations.

## Dashboard Gallery

### Main Dashboard

![Finance Dashboard](Screenshots/Finance%20Dashboard.png)

### Expense Analysis

![Expenses Plot](Screenshots/Expenses%20Plot.png)

### Savings Analysis

![Savings Plot](Screenshots/Savings%20plot.png)

## Documentation

Additional project documentation is available in the `Documentation` directory:

- `PROJECT_AUDIT.md` – Project structure, implementation details, and verification.
- `Steps.md` – Development process and step-by-step project documentation.

## License

This project is licensed under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license.

You are free to:
- Share and redistribute this project.
- Modify, adapt, and build upon the materials.
- Use the materials for commercial purposes.

**Attribution is required.** Please credit the original creator, include a link to this repository and the license, and indicate whether changes were made.

See the [LICENSE](LICENSE) file or read the [CC BY 4.0 legal code](https://creativecommons.org/licenses/by/4.0/legalcode).

**Note:** This license applies only to materials in this repository that the project creator has the rights to license. Third-party materials, if any, remain subject to their respective licenses.


---

**Finance Dashboard | Power BI**

An independent financial analytics and visualization project built using synthetic data.