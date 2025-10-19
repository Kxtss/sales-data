# 2019 Sales Data Analysis Project

**Data Source**: This analysis uses publicly available transactional sales data sourced from *Kaggle*: [Sales Data Analysis](https://www.kaggle.com/datasets/beekiran/sales-data-analysis).

## Main Objective

This project aims to conduct a comprehensive **Exploratory Data Analysis (EDA)** on the full year of 2019 sales data. The core goal is to understand business performance, identify key sales drivers, and define the best **marketing and logistics strategies** for the following year.

## Tools and Technologies

* **Language:** Python
* **Data Manipulation:** Pandas
* **Data Visualization:** Matplotlib

## Key Analysis & Findings

The analysis focused on transforming raw transactional data into actionable business insights:

### 1. Time-Based Performance
* **Peak Month:** **December** stands out as the month with the highest revenue, indicating strong holiday season demand.
* **Peak Hours:** Sales activity peaks notably at **12:00 PM (noon)** and **7:00 PM (post-work)**, suggesting key times for targeted advertising.

### 2. Geographic Performance
* **Top City:** **San Francisco** is the leading city in total revenue, followed by Los Angeles and New York. This concentration demands optimized logistics and inventory priority in these regions.

### 3. Product Performance
* **High Volume Products:** Products with lower unit prices, such as **AAA Batteries** and **Lightning/USB-C Cables**, lead the sales volume ranking.

## Project Structure

The analysis is documented step-by-step in the provided Jupyter Notebook (`SalesData.ipynb`).

| Section | Description | Key Action |
| :--- | :--- | :--- |
| **1. Data Loading & Exploration** | Initial import of the CSV file, checking structure, data types, and null values. | `pd.read_csv()`, `df.info()`, `df.head()` |
| **2. Data Cleaning & Transformation** | Handling missing values and ensuring correct data types. | Dropping null rows, converting `Order Date` to `datetime`. |
| **3. Data Analysis & Visualization** | Grouping data to answer business questions (Month, City, Product). | `df.groupby()`, `bar`, `barh`, Custom Matplotlib formatting. |
| **4. Strategic Conclusions** | Final summary of all findings and concrete recommendations. | Defining strategies for marketing schedule, inventory, and logistics priority. |

## Strategic Recommendations

The analysis led to the following actionable recommendations:

* **Marketing Focus:** Schedule targeted ads and promotions to run primarily during the **12:00 PM** and **7:00 PM** sales peaks.
* **Inventory & Logistics:** Ensure maximum inventory and priority shipping resources are allocated to **San Francisco** and during the month of **December**.
* **Pricing Strategy:** Leverage high-volume products (like cables and batteries) by promoting **Product Bundles** to increase the overall Average Order Value (AOV).

***