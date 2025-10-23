# Customer Behavior Data Analysis Project

## Project Overview
This project demonstrates an end-to-end data analytics workflow, designed to replicate real-world analytical tasks performed by data analysts.  
It focuses on analyzing customer purchase behavior to derive insights related to spending patterns, loyalty, and product performance.  
The workflow integrates Python, SQL, and Power BI to convert raw data into actionable business intelligence.

---

## Objectives
- Clean and prepare raw customer transaction data for analysis.
- Perform SQL-based business analysis to uncover patterns and trends.
- Visualize key insights using Power BI dashboards.
- Provide data-driven recommendations to support decision-making.

---

## Tech Stack

| Tool / Language | Purpose |
|------------------|----------|
| Python (Pandas, NumPy, Matplotlib, Seaborn) | Data cleaning, preprocessing, exploratory analysis |
| MySQL (via SQLAlchemy + PyMySQL) | Data storage |
| Power BI | Dashboard creation and visualization |
| Jupyter Notebook | Workflow documentation and execution |

---

## Project Workflow

### 1. Data Preparation & Modeling (Python)
- Imported and cleaned raw retail data.
- Handled missing values and standardized categorical variables.
- Engineered features such as total revenue and discount rates.
- Connected Python to MySQL using SQLAlchemy and loaded the processed dataset.

### 2. Business Analysis (SQL)
  Pushed the transformed database to MySQL, in order to ensure the smooth loading and connecting the database to PowerbI for creating the interactive dashboard.

### 3. Visualization & Insights (Power BI)
- Built an interactive dashboard visualizing:
  - Total and average revenue trends.
  - Customer segments (New, Returning, Loyal).
  - Product performance by category.
  - Revenue distribution across demographic groups.
  - Discount effectiveness.
- Enabled dynamic filters for category and time period analysis.

### 4. Reporting & Recommendations
- Compiled analytical findings into a final report.
- Highlighted key insights and strategic recommendations for marketing and retention improvement.

---

## Key Insights
- Female customers contributed marginally higher overall revenue.
- Subscribers showed a higher average spend compared to non-subscribers.
- Express shipping orders correlated with higher average purchase amounts.
- Loyal customers (more than 10 previous purchases) generated the highest lifetime value.
- Discounts were frequently used but did not always lead to higher-order revenue.

