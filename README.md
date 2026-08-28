# customer_behavior_analysis
data analytics projects showcasing customer behavior analysis using python, sql and power BI.

# Data Analytics Project — README

## Overview

This project demonstrates an end-to-end **data analytics workflow**, from loading and exploring raw data to producing SQL analysis, an interactive Power BI dashboard, a written report, and a presentation.

The project is designed to showcase practical skills in **Python, SQL, data cleaning, exploratory data analysis (EDA), data visualization, business intelligence, and data storytelling**.

## Dataset

The project uses a structured dataset containing business-related records for analysis.

Typical workflow:

* Load the raw dataset using Python.
* Inspect the dataset structure and data types.
* Identify missing values and duplicates.
* Check for inconsistent or invalid data.
* Clean and transform the data for analysis.
* Prepare the cleaned dataset for SQL and Power BI.

> **Dataset:** `data/customer_shopping_behavior.csv`

## Tools

| Tool                                | Purpose                                   |
| ----------------------------------- | ----------------------------------------- |
| **Python**                          | Data loading, cleaning, EDA, and analysis |
| **Pandas**                          | Data manipulation and transformation      |
| **Matplotlib / Seaborn**            | Data visualization                        |
| **Jupyter Notebook**                | Interactive analysis                      |
| **PostgreSQL / MySQL / SQL Server** | SQL-based data analysis                   |
| **Power BI**                        | Interactive dashboard and visualization   |
| **Gamma**                           | Presentation development                  |
| **Git & GitHub**                    | Version control and project sharing       |

## Steps

### 1. Load Dataset

The dataset is loaded into Python using Pandas.

```python
import pandas as pd

df = pd.read_csv("customer_shopping_behavior.csv")
```

### 2. Exploratory Data Analysis (EDA)

The dataset is explored to understand its structure and identify potential issues.

Key activities include:

* Checking rows and columns
* Inspecting data types
* Reviewing summary statistics
* Identifying missing values
* Detecting duplicate records
* Exploring distributions and relationships
* Creating visualizations

### 3. Data Cleaning

The raw data is cleaned and prepared for further analysis.

Main activities include:

* Handling missing values
* Removing duplicate records
* Correcting data types
* Standardizing categorical values
* Handling invalid or inconsistent records
* Creating calculated fields when required

### 4. SQL Analysis

The cleaned dataset is imported into a relational database and analyzed using SQL.

SQL analysis may include:

* Aggregations
* Filtering
* Sorting
* `GROUP BY`
* `JOIN`
* Subqueries
* Common Table Expressions (CTEs)
* Window functions
* Business KPI calculations

The project can be implemented using:

* PostgreSQL
* MySQL
* SQL Server

Example:

```sql
SELECT
    category,
    COUNT(*) AS total_records,
    SUM(revenue) AS total_revenue
FROM sales
GROUP BY category
ORDER BY total_revenue DESC;
```

### 5. Power BI Dashboard

The cleaned data and SQL results are used to create an interactive Power BI dashboard.

The dashboard focuses on:

* Key Performance Indicators (KPIs)
* Trends over time
* Category or segment performance
* Comparative analysis
* Interactive filters and slicers
* Business insights

## Dashboard

The Power BI dashboard provides an interactive view of the most important findings from the analysis.

### Key Dashboard Components

* **KPI Cards** — Important business metrics
* **Trend Analysis** — Performance over time
* **Category Analysis** — Comparison across categories
* **Geographical Analysis** — Regional performance, if applicable
* **Interactive Filters** — Allow users to explore specific segments

> Power BI file: `customer_behavior_dashboard.pbix`

## Results

The analysis converts raw data into actionable insights.

Key outcomes may include:

* Identification of important business trends
* Identification of high- and low-performing categories
* Analysis of customer or product performance
* Detection of patterns and anomalies
* Measurement of important business KPIs
* Data-driven recommendations for decision-making

The final insights are presented through the **Power BI dashboard, analytical report, and Gamma presentation**.

## Report

A detailed report documents the analytical process and findings.

The report covers:

1. Business problem
2. Dataset description
3. Data preparation
4. EDA findings
5. SQL analysis
6. Dashboard insights
7. Key results
8. Recommendations
9. Conclusion

> Report: `Customer-Shopping-Behavior-Analysis.pdf`

## Presentation

A concise presentation is created using **Gamma** to communicate the project to a business or technical audience.

The presentation summarizes:

* Business objective
* Dataset
* Analytical approach
* Key findings
* Dashboard
* Recommendations
* Conclusion

> Presentation: `Customer-Shopping-Behavior-Analysis.pptx`

## Project Structure

```text
data-analytics-project/
│
├── customer_shopping_behavior.csv
│
├── Customer__Shopping_Behavior_Analysis.ipynb
│
├── customer_behavior.sql
│
├── customer_behavior_dashboard.pbix
│
├── Customer-Shopping-Behavior-Analysis.pdf
│
├── Customer-Shopping-Behavior-Analysis.pptx
│
├── README.md
```

## How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/celvingazinda54/customer_behavior_analysis.git
cd customer_behavior_analysis
```

### 2. Install Python Dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the Analysis

Open the Jupyter Notebook:

```bash
jupyter notebook
```

Then open:

```text
Customer__Shopping_Behavior_Analysis.ipynb
```

Run the notebook cells to load, explore, and clean the dataset.

### 4. Run SQL Analysis

Import the cleaned dataset into **PostgreSQL, MySQL, or SQL Server**, then execute the queries in:

```text
customer_behavior.sql
```

### 5. Open the Power BI Dashboard

Open:

```text
customer_behavior_dashboard.pbix
```

Refresh the data connection if required.

### 6. Review the Report and Presentation

The final analytical report and presentation are available in:

```text
Customer-Shopping-Behavior-Analysis.pdf
Customer-Shopping-Behavior-Analysis.pptx
```

## Skills Demonstrated

* Python
* Pandas
* Exploratory Data Analysis
* Data Cleaning
* SQL
* PostgreSQL / MySQL / SQL Server
* Data Visualization
* Power BI
* Dashboard Development
* Business Intelligence
* Data Storytelling
* Business Analysis
* Git & GitHub

## Conclusion

This project demonstrates the complete process of transforming **raw data into meaningful business insights**, combining Python-based analysis, SQL, Power BI visualization, and professional data storytelling.

It serves as a portfolio project showcasing practical **end-to-end data analytics skills** relevant to Data Analyst and Business Intelligence roles.
