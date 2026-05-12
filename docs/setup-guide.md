# Setup Guide

## 1. Create virtual environment

```bash
python -m venv .venv
```

Activate:

```bash
# Windows
.venv\Scripts\activate

# Mac/Linux
source .venv/bin/activate
```

## 2. Install dependencies

```bash
pip install -r requirements.txt
```

## 3. Configure Kaggle API

Place `kaggle.json` in:

```text
C:\Users\<YourUsername>\.kaggle\kaggle.json
```

or:

```text
~/.kaggle/kaggle.json
```

## 4. Configure SQL Server

Update the SQLAlchemy connection string inside the notebook.

## 5. Run notebook

```bash
jupyter notebook notebooks/order-data-analysis.ipynb
```

## 6. Run SQL analytics

Open:

```text
sql/retail_orders_analytics.sql
```

in SQL Server Management Studio or Azure Data Studio.
