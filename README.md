# 🏠 Canadian Housing Market Analytics Pipeline

**Azure Data Factory · Azure Data Lake Storage Gen2 · Azure Synapse Analytics · Power BI · SQL · Python**

An end-to-end data analytics project that turns official Canadian government data into an interactive dashboard on **house price trends, housing supply and interest rate decisions** across major Canadian cities and provinces.

---

## 📑 Contents

- [Project Overview](#-project-overview)
- [Architecture](#️-architecture)
- [Tech Stack](#️-tech-stack)
- [Data Sources](#-data-sources)
- [Dashboard](#-dashboard)
- [Key Insights](#-key-insights)
- [SQL Analysis](#-sql-analysis)
- [Data Quality Validation](#-data-quality-validation)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Glossary](#-glossary)
- [Credits](#-credits)

---

## 🎯 Project Overview

This project explores four questions:

1. How have new housing prices changed over time?
2. How do Toronto, Vancouver, Calgary and Edmonton compare?
3. How have prices moved alongside interest rate changes?
4. Which provinces are building the most homes?

To answer them, the data is ingested into Azure cloud storage, queried with SQL and presented in a four-page Power BI dashboard.

---

## 🏗️ Architecture

```
Statistics Canada + Bank of Canada     Official source data
                ↓
Azure Data Factory                     Ingestion and orchestration
                ↓
Azure Data Lake Storage Gen2           Storage (raw/ → clean/ layers)
                ↓
Azure Synapse Analytics                SQL querying (serverless SQL pool)
                ↓
Power BI                               4-page interactive dashboard
```

### Design highlights

- **Managed Identity** authentication between Data Factory and Data Lake
- **Serverless SQL pool**, which is billed per query with no dedicated compute to provision
- **External tables**, so Synapse queries files directly in the Data Lake
- **Hierarchical namespace** enabled on Data Lake Gen2

---

## 🛠️ Tech Stack

| Tool | Role in the project |
|---|---|
| Azure Data Factory | Pipeline orchestration and data ingestion |
| Azure Data Lake Storage Gen2 | Cloud storage with raw and clean layers |
| Azure Synapse Analytics | Serverless SQL pool and external tables |
| SQL | 10 business queries |
| Power BI and DAX | Interactive dashboard and calculations |
| Python and Pandas | Automated data quality checks |
| Git and GitHub | Version control and documentation |

---

## 📦 Data Sources

| Dataset | Source | Rows |
|---|---|---:|
| New Housing Price Index | Statistics Canada, table 18-10-0205-01 | 64,920 |
| Housing Starts | CMHC data via Statistics Canada, table 34-10-0135-01 | 56,348 |
| Interest Rate History | Bank of Canada policy rate decisions | 123 |

All data comes from official Canadian open data publications.

---

## 📊 Dashboard

| Page | What it shows |
|---|---|
| **1. National Overview** | Price index trend and interest rate history |
| **2. City Comparison** | Toronto, Vancouver, Calgary and Edmonton side by side |
| **3. Interest Rate Impact** | Rate hike analysis and price correlation |
| **4. Housing Supply** | Housing starts and completions by province |

Dashboard file: `powerbi/canadian_housing_dashboard.pbix`

---

## 💡 Key Insights

- Canadian housing prices **peaked during the 2022 rate hiking cycle**.
- **Ontario and British Columbia** consistently lead the country in housing starts.
- Post-COVID price growth **exceeded 30%** in key Canadian cities.
- Interest rate cuts in **2024** showed early signs of stimulating a market recovery.

> These findings reflect the data available when the analysis was carried out. A relationship between interest rates and prices does not by itself show that one caused the other.

---

## 🔍 SQL Analysis

The 10 business queries demonstrate:

- External tables over Azure Data Lake Gen2
- Common Table Expressions (CTEs)
- Window functions, including `RANK` and running totals
- Joins between housing price and interest rate data
- Period classification with `CASE WHEN`
- Before-and-after analysis of rate hikes
- Top-N filtering with ranking

---

## ✅ Data Quality Validation

A Python and Pandas script automates checks for:

- Missing values
- Duplicate records
- Numerical data consistency

### Results: Housing Starts dataset

| Metric | Result |
|---|---:|
| Total records | 56,348 |
| Total columns | 17 |
| Duplicate records | 0 |
| Invalid numeric values | 0 |
| Missing housing values | 0 |

---

## 📁 Project Structure

```
├── data/
│   ├── housing_price_index.csv          # Statistics Canada price index
│   ├── housing_starts.csv               # CMHC housing starts by province
│   └── interest_rates.csv               # Bank of Canada overnight rate
├── synapse/
│   ├── 01_database_setup.sql            # Master key, credentials, data source
│   ├── 02_external_tables.sql           # 3 external tables on the Data Lake
│   └── 03_business_queries.sql          # 10 business SQL queries
├── scripts/
│   └── data_quality_check.py            # Data validation script
└── powerbi/
    └── canadian_housing_dashboard.pbix  # Power BI dashboard
```

---

## 🚀 Getting Started

### Prerequisites

- An Azure subscription ([free account](https://azure.microsoft.com/free))
- Power BI Desktop
- Python 3 with `pip`

### Run the Azure pipeline

1. Create a Resource Group.
2. Inside it, create a Data Lake Gen2 storage account, a Data Factory and a Synapse workspace.
3. Upload the CSV files from `data/` to the `raw/` folder of the Data Lake.
4. Run the Data Factory pipeline to copy the data to the `clean/` folder.
5. Run the Synapse SQL scripts in order, from `01` to `03`.
6. Connect Power BI to Synapse, or load the CSV files directly.

### Run the data quality checks

From the project root:

```bash
pip install pandas
python scripts/data_quality_check.py
```

---

## 📖 Glossary

| Term | Meaning |
|---|---|
| **New Housing Price Index** | A measure of how builders' selling prices for new homes change over time |
| **Housing starts** | Homes on which construction has begun |
| **Completions** | Homes on which construction has finished |
| **Policy (overnight) rate** | The Bank of Canada's key interest rate, which influences borrowing costs |
| **CMHC** | Canada Mortgage and Housing Corporation |

---

## 🤝 Credits

| Contribution | Author |
|---|---|
| Original project: pipeline, SQL analysis and dashboard | [Akshay Tanpure](https://github.com/Akshay-Tanpure/canadian-housing-analytics) |
| Data quality validation | [Onkar Tanpure](https://github.com/onkartanpure3-ds) |

## 📫 Connect with the original author

- **LinkedIn:** [akshay-tanpure](https://www.linkedin.com/in/akshay-tanpure/)
- **GitHub:** [Akshay-Tanpure](https://github.com/Akshay-Tanpure)
