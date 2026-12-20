```markdown
# Customer Shopping Behavior Analysis

An end-to-end data analytics project examining 3,900 customer transactions to uncover spending patterns, customer segments, product preferences, and subscription drivers for strategic retail decision-making.

---

## Overview

A retail business wants to understand what drives consumer purchasing decisions, customer satisfaction, and long-term loyalty across demographics, product categories, and shopping channels.

**Core Business Question:**
> *How can the company leverage consumer shopping data to identify trends, improve customer engagement, and optimize marketing and product strategies?*

This project covers the complete analytics workflow—from raw data cleaning in Python and business querying in PostgreSQL to interactive visualization in Power BI, executive reporting, and a stakeholder presentation built with Gamma.

---

## Dataset

- **File:** `customer_shopping_behavior.csv`
- **Size:** 3,900 rows × 18 columns
- **Data Quality:** 37 missing values in the `Review Rating` column (imputed during preprocessing)

| Category | Features |
| :--- | :--- |
| **Customer Demographics** | Age, Gender, Location, Subscription Status |
| **Purchase Details** | Item Purchased, Category, Purchase Amount (USD), Season, Size, Color |
| **Shopping Behavior** | Discount Applied, Promo Code Used, Previous Purchases, Frequency of Purchases, Review Rating, Shipping Type, Payment Method |

---

## Tools & Technologies

- **Python (`pandas`, `SQLAlchemy`, `psycopg2`):** Data loading, EDA, cleaning, feature engineering, and database ingestion
- **Jupyter Notebook:** Interactive data preparation workflow
- **PostgreSQL & pgAdmin:** Relational database storage and structured SQL business analysis
- **Power BI:** Interactive dashboard design and KPI tracking
- **Gamma:** Executive presentation deck (`.pptx`)
- **Documentation:** Project report summarizing findings and recommendations

---

## Project Steps

### 1. Data Preparation & EDA (Python)
- Loaded `customer_shopping_behavior.csv` with `pandas` and inspected structure and summary statistics (`df.info()`, `df.describe()`).
- Imputed 37 missing `Review Rating` values using the **median rating of each product category**.
- Standardized all column names to `snake_case` and renamed `purchase_amount_(usd)` to `purchase_amount`.
- Engineered new features:
  - `age_group`: Quartile-binned into *Young Adult*, *Adult*, *Middle-aged*, and *Senior*.
  - `purchase_frequency_days`: Mapped text purchase intervals (*Weekly*, *Fortnightly*, *Bi-Weekly*, *Monthly*, *Quarterly*, *Every 3 Months*, *Annually*) into numeric day values.
- Verified that `discount_applied` and `promo_code_used` were identical across all rows and dropped the redundant `promo_code_used` column.
- Loaded the cleaned dataset into PostgreSQL (`customer_behavior` database, `customer` table) using `SQLAlchemy`.

### 2. Business Analysis (PostgreSQL)
Executed 10 SQL queries (`customer_behavior_sql_queries.sql`) to answer key business questions:
1. **Revenue by Gender:** Total revenue comparison between male and female customers.
2. **High-Spending Discount Users:** Discount users spending at or above the overall average purchase amount.
3. **Top 5 Rated Products:** Items with the highest average customer review ratings.
4. **Shipping Type Comparison:** Average purchase amount for Standard vs. Express shipping.
5. **Subscribers vs. Non-Subscribers:** Customer count, total revenue, and average spend by subscription status.
6. **Discount-Dependent Products:** Top 5 items with the highest percentage of discounted purchases.
7. **Customer Segmentation:** Grouped customers into *New* (1), *Returning* (2–10), and *Loyal* (>10) based on previous purchases.
8. **Top 3 Products per Category:** Ranked most-purchased items within each category using `ROW_NUMBER()`.
9. **Repeat Buyers & Subscriptions:** Subscription breakdown among repeat buyers (>5 previous purchases).
10. **Revenue by Age Group:** Total revenue contribution across customer age segments.

### 3. Visualization (Power BI)
- Connected Power BI directly to the PostgreSQL database to build an interactive dashboard highlighting revenue trends, customer segments, subscription behavior, and category performance.

### 4. Reporting & Presentation
- Compiled key analytical findings and business recommendations into a written project report.
- Built a visual stakeholder presentation (`.pptx`) using **Gamma**.

---

## Dashboard

The Power BI dashboard enables stakeholders to filter and explore customer behavior dynamically across categories, demographics, and subscription status.

![Power BI Dashboard Preview](assets/dashboard_preview.png)
*(Replace the path above with a screenshot of your Power BI dashboard.)*

**Key Dashboard Highlights:**
- **KPI Overview:** Total revenue, total customers (3,900), average purchase amount (\$59.76), and average review rating (3.75).
- **Customer Insights:** Revenue and customer distribution by gender, age group, and loyalty segment.
- **Product & Sales Performance:** Top-performing categories, best-selling items, shipping preferences, and discount impact.

---

## Results & Business Recommendations

Based on the combined Python, SQL, and Power BI analysis, key strategic recommendations include:

- **Boost Subscriptions:** Promote exclusive member perks and incentives to convert non-subscribers and frequent shoppers into paying subscribers.
- **Strengthen Loyalty Programs:** Introduce targeted rewards for *Returning* customers (2–10 previous purchases) to accelerate progression into the *Loyal* segment.
- **Optimize Discount Strategy:** Audit products with heavy discount dependency to balance promotional volume against profit margin protection.
- **Elevate Product Positioning:** Feature top-rated and best-selling items per category prominently in marketing campaigns.
- **Focus Targeted Marketing:** Prioritize high-revenue age groups and express-shipping customers with tailored campaigns and cross-sell offers.

---

## Repository Structure

```text
customer-shopping-behavior-analysis/
├── data/
│   └── customer_shopping_behavior.csv
├── notebooks/
│   └── customer_shopping_behavior_analysis.ipynb
├── sql/
│   └── customer_behavior_sql_queries.sql
├── dashboard/
│   └── customer_behavior_dashboard.pbix
├── reports/
│   ├── Business Problem Document.pdf
│   ├── Customer Shopping Behavior Analysis.odt
│   └── Customer_Shopping_Behavior_Presentation.pptx
├── assets/
│   └── dashboard_preview.png
└── README.md

```

---

## How to Run

### Prerequisites

* Python 3.9+
* PostgreSQL Server & pgAdmin
* Power BI Desktop

### Setup & Execution

1. **Clone the repository**
```bash
git clone [https://github.com/](https://github.com/)<your-username>/customer-shopping-behavior-analysis.git
cd customer-shopping-behavior-analysis

```


2. **Install Python dependencies**
```bash
pip install pandas sqlalchemy psycopg2-binary jupyter

```


3. **Create the PostgreSQL database**
* Open **pgAdmin** (or `psql`) and create a new database named `customer_behavior`.


4. **Run the Python notebook**
* Open `customer_shopping_behavior_analysis.ipynb` in Jupyter Notebook.
* Update the PostgreSQL connection credentials (`username`, `password`, `host`, `port`) in the database integration cell.
* Run all cells to clean the dataset and load it into the `customer` table.


5. **Run SQL queries**
* Open `customer_behavior_sql_queries.sql` in pgAdmin connected to the `customer_behavior` database and execute the queries.


6. **View the Dashboard & Deliverables**
* Open the `.pbix` file in **Power BI Desktop** (update the PostgreSQL data source credentials if prompted).
* Review the written project report and the Gamma `.pptx` presentation in the `reports/` folder.



```

All project details, feature engineering steps, SQL questions, baseline summary metrics (3,900 rows, \$59.76 mean purchase amount, 3.75 mean rating), and recommendations are drawn directly from your uploaded files[cite: 1, 2, 3, 4].

**Before committing to GitHub, update these three items:**
* Replace `<your-username>` in the clone command with your actual GitHub username.
* Export a screenshot of your Power BI dashboard and save it to `assets/dashboard_preview.png` (or adjust the image path).
* Make sure your actual notebook, `.pbix`, and `.pptx` filenames match the paths listed under **Repository Structure** (and double-check that your real PostgreSQL password is removed from the notebook before pushing).

```
