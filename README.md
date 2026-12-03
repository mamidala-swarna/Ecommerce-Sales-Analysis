# Ecommerce Sales Analysis

## Project Description

This project analyzes ecommerce order data to understand sales performance, customer purchasing patterns, product and category performance, city-level demand, payment preferences, and order outcomes. It covers the complete analytics workflow, including raw-data preparation in Python, storage in PostgreSQL, business analysis using SQL, and interactive visualization in Power BI.

The project starts with an uncleaned 524-record Excel dataset and produces a cleaned CSV dataset with additional calculated fields for sales, net amount, profit, month, year, and weekday.

## Objectives

- Clean and standardize ecommerce transaction data.
- Remove duplicate and invalid records.
- Calculate key sales and profitability metrics.
- Identify top-performing products and cities.
- Analyze monthly sales trends and payment-mode usage.
- Examine cancelled and returned orders.
- Build a Power BI dashboard for business reporting.

## Dataset

The primary source file is `Ecommerce_Unclean_Project.xlsx`. The cleaned and enriched output is `Clean_Ecommerce.csv`.

The dataset contains order, customer, product, location, payment, status, and delivery information:

- Order ID and order date
- Customer name, email, phone, city, and state
- Product and category
- Quantity and unit price
- Discount and payment mode
- Order and delivery status
- Sales, net amount, profit, month, year, and weekday

## Data Cleaning and Preparation

The cleaning process is implemented in `ecommerce.ipynb` using Pandas and NumPy. It includes:

- Loading the source Excel data
- Checking dataset structure and missing values
- Removing duplicate records
- Replacing invalid placeholders such as `N/A`, `NULL`, and blank values
- Converting date and numeric columns
- Removing orders with zero or negative quantities
- Filling missing discount values with zero
- Filling missing phone numbers with `Unknown`
- Using the order date when a delivery date is missing
- Creating sales, net amount, profit, month, year, and weekday fields
- Exporting the final cleaned dataset to CSV

### Derived Fields

- **Sales:** Quantity x Unit Price
- **Net Amount:** Sales - Discount Amount
- **Profit:** 20% of Net Amount
- **Month:** Month name derived from the order date
- **Year:** Year derived from the order date
- **Weekday:** Day name derived from the order date

## SQL Analysis

`ecommerce_sql_queries.sql` contains queries for the following business questions:

- Total number of orders
- Total sales
- Top-selling products
- Top-performing cities
- Monthly sales
- Highest-profit products
- Payment-mode distribution
- Cancelled orders

The cleaned data is loaded into PostgreSQL and analyzed through the `ORDERS` table.

## Power BI Dashboard

`ecommerce data analysis.pbix` contains the Power BI dashboard used to present the ecommerce analysis visually. The dashboard supports reporting across sales, profit, product, city, month, payment mode, and order status.

## Project Files

| File | Description |
| --- | --- |
| `Ecommerce_Unclean_Project.xlsx` | Original uncleaned ecommerce data |
| `Clean_Ecommerce.csv` | Cleaned and feature-engineered ecommerce dataset |
| `ecommerce.ipynb` | Python data cleaning and transformation workflow |
| `ecommerce_sql_queries.sql` | SQL queries for ecommerce analysis |
| `ecommerce data analysis.pbix` | Interactive Power BI dashboard |
| `Steps of Cleaning.docx` | Documentation of the data-cleaning process |

## Tools and Technologies

- Python
- Pandas
- NumPy
- Jupyter Notebook
- OpenPyXL
- PostgreSQL
- SQLAlchemy and Psycopg
- SQL
- Microsoft Power BI

## How to Run

### 1. Prepare the Python environment

```bash
pip install pandas numpy openpyxl sqlalchemy psycopg2-binary
```

### 2. Clean the data

Open `ecommerce.ipynb` in Jupyter Notebook and run the cells in order. Ensure the notebook is located in the project directory with `Ecommerce_Unclean_Project.xlsx`.

### 3. Run SQL analysis

Import `Clean_Ecommerce.csv` into a PostgreSQL table named `ORDERS`, then run the queries in `ecommerce_sql_queries.sql`.

### 4. View the dashboard

Open `ecommerce data analysis.pbix` in Microsoft Power BI Desktop.
