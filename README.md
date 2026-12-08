# Customer Shopping Behavior Analysis


![1796757388464](image/README/1796757388464.png)

An end-to-end data analytics project that examines 3,900 retail customer records to identify purchasing patterns, customer segments, revenue drivers, and opportunities for data-driven marketing and retention decisions.

The project combines Python for data preparation, SQL for business analysis, and Power BI for interactive reporting.

## Project Objectives

- Clean, transform, and prepare customer transaction data.
- Segment customers based on age and purchase history.
- Analyze revenue and purchase behavior across customer demographics.
- Compare the performance of subscriptions, discounts, shipping methods, and product categories.
- Build an interactive dashboard for stakeholders.
- Produce an executive report summarizing findings and recommendations.

## Tools and Technologies

- **Python:** pandas
- **Jupyter Notebook:** data exploration and transformation
- **SQL:** PostgreSQL, MySQL, or Microsoft SQL Server
- **SQLAlchemy:** loading the prepared dataset into a SQL database
- **Power BI:** interactive dashboard and visualization
- **CSV:** source dataset

## Dataset

The dataset contains 3,900 customer transactions with 18 original fields, including:

- Customer ID and demographic details
- Product name, category, size, and color
- Purchase amount and review rating
- Location and season
- Subscription and discount status
- Shipping type and payment method
- Previous purchases and purchase frequency

The source file is [customer_shopping_behavior.csv](./customer_shopping_behavior.csv).

## Project Files

| File                                                                                        | Description                                                                            |
| ------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| [Customer_Shopping_Behavior_Analysis.ipynb](./Customer_Shopping_Behavior_Analysis.ipynb)     | Python workflow for loading, profiling, cleaning, transforming, and exporting the data |
| [customer_shopping_behavior.csv](./customer_shopping_behavior.csv)                           | Raw customer shopping behavior dataset                                                 |
| [customer_behavior_sql_queries.sql](./customer_behavior_sql_queries.sql)                     | SQL queries for business questions and customer segmentation                           |
| [customer_behavior_dashboard.pbix](./customer_behavior_dashboard.pbix)                       | Power BI dashboard                                                                     |
| [Customer Shopping Behavior Analysis.pdf](<./Customer%20Shopping%20Behavior%20Analysis.pdf>) | Analysis report                                                                        |
| [Business Problem Document.pdf](<./Business%20Problem%20%20Document.pdf>)                    | Original business problem and project requirements                                     |

## Analysis Workflow

1. Import and inspect the source CSV with pandas.
2. Review schema, summary statistics, and missing values.
3. Standardize column names to snake_case.
4. Impute missing review ratings using the median rating for each product category.
5. Create customer age groups using quartile-based segmentation:
   - Young Adult
   - Adult
   - Middle-aged
   - Senior
6. Convert purchase frequency labels into an approximate number of days.
7. Remove the redundant promo-code field because it matches discount-application behavior.
8. Load the prepared data into a relational database.
9. Use SQL to answer customer, revenue, product, and loyalty questions.
10. Visualize trends and segments in Power BI.

## SQL Analysis

[customer_behavior_sql_queries.sql](./customer_behavior_sql_queries.sql) includes queries for:

- Revenue by gender
- High-spending customers who used a discount
- Products with the highest average review ratings
- Shipping-method spending comparisons
- Subscriber versus non-subscriber revenue
- Discount usage by product
- New, returning, and loyal customer segmentation
- Top products within each category
- Subscription likelihood among repeat buyers
- Revenue contribution by age group

## Getting Started

### 1. Clone the repository

```bash
git clone <repository-url>
cd customer-trends-data-analysis-SQL-Python-PowerBI
```

### 2. Install Python packages

```bash
pip install pandas sqlalchemy psycopg2-binary pymysql pyodbc
```

For PostgreSQL, MySQL, or SQL Server, install the database-specific connector supported by your environment.

### 3. Run the notebook

Open [Customer_Shopping_Behavior_Analysis.ipynb](./Customer_Shopping_Behavior_Analysis.ipynb) in Jupyter Notebook, JupyterLab, or VS Code.

Run the cells to:

- Load the CSV
- Clean missing review ratings
- Create age and purchase-frequency features
- Standardize column names
- Connect to your SQL database
- Load the prepared table as `customer`

Use environment variables or a secrets manager for database credentials instead of storing passwords in source code.

### 4. Run the SQL analysis

1. Create a database such as `customer_behavior`.
2. Load the transformed data into the `customer` table.
3. Open [customer_behavior_sql_queries.sql](./customer_behavior_sql_queries.sql).
4. Execute the queries using PostgreSQL, MySQL, or your selected SQL database.

> The query file uses PostgreSQL-style features such as `::numeric`, `ROUND`, and `LIMIT`. Adjust dialect-specific syntax when running it in MySQL or SQL Server.

### 5. Open the Power BI report

Open [customer_behavior_dashboard.pbix](./customer_behavior_dashboard.pbix) in Power BI Desktop. Connect or refresh the report against the `customer` table in your SQL database.
