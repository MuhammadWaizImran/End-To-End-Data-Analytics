# 🚀 End-to-End Retail Orders Analytics Pipeline

<div align="center">

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Transformation-150458?style=for-the-badge&logo=pandas&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-Analytics%20Warehouse-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![Kaggle](https://img.shields.io/badge/Kaggle-Dataset%20Extraction-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

### A complete data analytics workflow from Kaggle extraction to SQL Server business insights.

</div>

---

## 🌟 Project Overview

This project demonstrates a real-world **end-to-end retail data analytics pipeline**.

It extracts retail orders data from Kaggle, cleans and transforms it using Python/Pandas, loads the curated dataset into SQL Server, and runs advanced SQL analytics to uncover business insights.

This is a strong portfolio project for:

- Data Analyst roles
- Data Engineering internships
- Business Intelligence portfolios
- SQL interview preparation
- End-to-end analytics demonstrations

---

## 🏗️ Architecture

```text
Kaggle Retail Orders Dataset
          ↓
Python Extraction
          ↓
Pandas Cleaning + Feature Engineering
          ↓
SQL Server Load
          ↓
Advanced SQL Analytics
          ↓
Business Insights & Reporting
```

---

## 🎯 Business Questions Solved

- Which products generate the highest revenue?
- Which regions have the strongest sales performance?
- What is the year-over-year sales growth?
- Which product categories perform best by month?
- Which sub-categories show the highest profit growth?
- What are the most valuable products across each region?

---

## ✨ Key Features

- Automated dataset extraction workflow
- Clean Pandas transformation pipeline
- Missing value handling
- Column standardization
- Feature engineering for:
  - discount
  - sale price
  - profit
- SQL Server loading with SQLAlchemy
- Advanced business analytics with SQL
- Clean GitHub-ready project structure
- Documentation for setup, transformations, and analytics

---

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| Dataset Source | Kaggle |
| Processing | Python, Pandas |
| Notebook | Jupyter |
| Database | SQL Server |
| Connector | SQLAlchemy, PyODBC |
| Analytics | SQL |
| Version Control | GitHub |

---

## 📂 Repository Structure

```bash
End-to-End-Retail-Orders-Analytics-Pipeline/
│
├── notebooks/
│   └── order-data-analysis.ipynb
│
├── data/
│   └── orders.csv.zip
│
├── sql/
│   └── retail_orders_analytics.sql
│
├── docs/
│   ├── project-overview.md
│   ├── data-transformations.md
│   ├── analytics-queries.md
│   └── setup-guide.md
│
├── .github/
│   └── workflows/
│       └── project-check.yml
│
├── .env.example
├── .gitignore
├── requirements.txt
├── pyproject.toml
├── LICENSE
└── README.md
```

---

## 🔄 Pipeline Workflow

### 1. Extract

Retail order data is downloaded from Kaggle and loaded into a Pandas DataFrame.

### 2. Transform

The data is cleaned and enriched:

```text
list_price + discount_percent
        ↓
discount amount
        ↓
sale price
        ↓
profit
```

### 3. Load

The cleaned dataset is loaded into SQL Server as an analytics-ready table.

### 4. Analyze

SQL queries generate insights around revenue, growth, products, categories, and regional performance.

---

## 📊 Analytics Included

### Top Revenue Products

Identifies the products generating the highest total revenue.

### Regional Product Performance

Finds top products in each region using SQL ranking/window logic.

### Year-over-Year Sales Growth

Compares monthly performance between years.

### Category-Wise Trends

Finds the strongest sales month for each category.

### Profit Growth

Highlights sub-categories with the best profit growth.

---

## ⚙️ Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/End-to-End-Retail-Orders-Analytics-Pipeline.git
cd End-to-End-Retail-Orders-Analytics-Pipeline
```

### 2. Create Virtual Environment

```bash
python -m venv .venv
```

Activate it:

```bash
# Windows
.venv\Scripts\activate

# Mac/Linux
source .venv/bin/activate
```

### 3. Install Requirements

```bash
pip install -r requirements.txt
```

### 4. Configure Kaggle API

Place your `kaggle.json` inside:

```text
C:\Users\<YourUsername>\.kaggle\kaggle.json
```

or:

```text
~/.kaggle/kaggle.json
```

### 5. Configure SQL Server

Update the notebook connection string:

```python
engine = sal.create_engine(
    "mssql+pyodbc://SERVER_NAME/DATABASE_NAME?driver=ODBC+Driver+17+for+SQL+Server"
)
```

### 6. Run Notebook

```bash
jupyter notebook notebooks/order-data-analysis.ipynb
```

### 7. Run SQL Analytics

Open:

```text
sql/retail_orders_analytics.sql
```

in SQL Server Management Studio or Azure Data Studio.

---

## 🧠 What This Project Demonstrates

- End-to-end analytics thinking
- Data extraction from external platforms
- Python data cleaning
- SQL Server integration
- Business metric creation
- Advanced SQL analytics
- Portfolio-ready documentation
- Real-world BI problem solving

---

## 🚀 Future Improvements

- Add Power BI dashboard
- Add automated pipeline scheduling
- Add dbt transformation layer
- Add Docker environment
- Add Airflow orchestration
- Add data validation checks
- Add cloud warehouse version using Snowflake or Redshift

---

## 👨‍💻 Author

**Waiz Imran**

Cloud Data Engineer | Python | SQL | Data Analytics | ETL Pipelines

---

## ⭐ Support

If this project helps you learn end-to-end analytics, consider giving it a star.

<div align="center">

### Built to turn raw retail data into business decisions 🚀

</div>
