# Superstore Sales Analysis | Power BI

A Power BI project built around the Sample Superstore sales dataset and a separate sales-targets file. The repository is organized to make the project files, source data, and dashboard screenshots easy to explore.

## Project Overview

This project uses:
- **Superstore sales data** (`superstore_sales_2019.xls`)
- **Sales targets data** (`sales_targets.csv`), containing Year, Region, and Sales Target fields
- **Power BI Project file** (`Superstore.pbip`)

The goal is to explore Superstore sales data and compare sales performance with the provided targets. The exact KPIs, report pages, and visual findings should be documented here after the final dashboard is added and reviewed.

## Repository Structure

```text
Superstore-PowerBI-Portfolio/
│
├── Superstore.pbip
├── Superstore.Report/                 # Add the report folder exported by Power BI
│
├── data/
│   └── raw/
│       ├── superstore_sales_2019.xls
│       └── sales_targets.csv
│
├── dashboard-screenshots/
│   ├── overview.png                   # Add your screenshot(s)
│   └── .gitkeep
│
├── .gitignore
└── README.md
```

## Tools & Technologies

- Microsoft Power BI Desktop
- Power BI Project format (`.pbip`)
- Excel (`.xls`)
- CSV

## Data Sources

| File | Description |
|---|---|
| `superstore_sales_2019.xls` | Source Superstore sales dataset |
| `sales_targets.csv` | Sales targets by year and region |

## Dashboard Preview

Explore the Power BI dashboard through the following screenshots:

| Dashboard Overview | Regional Performance | Sales Analysis |
|:---:|:---:|:---:|
| ![Dashboard Overview](dashboard_screenshots/dashboard-overview.png) | ![Regional Performance](dashboard_screenshots/regional-performance.png) | ![Sales Analysis](dashboard_screenshots/sales-analysis.png) |

| Sales Trends | Detailed Sales Report |
|:---:|:---:|
| ![Sales Trends](dashboard_screenshots/sales-trends.png) | ![Detailed Sales Report](dashboard_screenshots/detailed-sales-report.png) |
## How to Open the Project

1. Download or clone this repository.
2. Make sure `Superstore.pbip` and its matching `Superstore.Report` folder are in the same directory.
3. Open `Superstore.pbip` using Power BI Desktop.
4. If Power BI asks you to locate the source files, update the data-source paths to the files in `data/raw/`.
5. Refresh the data if required.

> **Important:** The uploaded `Superstore.pbip` file references a folder named `Superstore.Report`. That report folder was not included in the files provided for this repository setup. Add the actual `Superstore.Report` folder from your Power BI project before publishing the repository as a complete, openable project. Do not create an empty replacement folder.

## Key Findings

_Add verified findings from the completed dashboard here, such as top-performing regions, sales trends, and actual-versus-target performance. Only include results confirmed by the report._

## Author

**Ramy Rashad**  
Software Engineering Student | Junior Data Analyst

- GitHub: [RamyRashad7](https://github.com/RamyRashad7)
- LinkedIn: [Ramy Rashad](https://www.linkedin.com/in/ramyrashad-635b64283/)

---

If you find this project useful, feel free to explore the repository and connect with me.
