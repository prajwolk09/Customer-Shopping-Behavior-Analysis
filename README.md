# Customer Shopping Behavior Analysis

## 📌 Project Overview

This project analyzes customer shopping behavior using transactional data from 3,900 purchases across multiple product categories. The objective is to uncover meaningful insights into customer spending patterns, product preferences, subscription behavior, and purchasing trends to support data-driven business decisions.

The project demonstrates an end-to-end data analytics workflow using **Python**, **PostgreSQL**, and **Power BI**, covering data cleaning, exploratory analysis, SQL-based business queries, and interactive dashboard visualization.

<p align="center">
  <img src="Screenshot 2026-01-16 111723.png"/>
</p>


---

## 📊 Dataset Description

* **Total Records:** 3,900 transactions
* **Total Features:** 18 columns

### Key Features

* **Customer Demographics:** Age, Gender, Location, Subscription Status
* **Purchase Information:** Item Purchased, Category, Purchase Amount, Season, Size, Color
* **Behavioral Data:** Discounts Applied, Previous Purchases, Purchase Frequency, Review Rating, Shipping Type

> Note: The dataset contained missing values in the *Review Rating* column, which were handled during preprocessing.

---

## 🛠️ Tools & Technologies

* **Python** (pandas, numpy) – Data cleaning, preprocessing, and exploratory data analysis
* **PostgreSQL** – Structured SQL analysis and business queries
* **Power BI** – Interactive data visualization and dashboard creation
* **Jupyter Notebook / VS Code** – Development environment

---

## 🔍 Data Analysis Workflow

### 1. Exploratory Data Analysis (Python)

* Loaded and explored the dataset using pandas
* Handled missing values using median imputation by product category
* Standardized column names for consistency
* Engineered new features such as `age_group` and `purchase_frequency_days`
* Validated data consistency and removed redundant columns
* Exported the cleaned dataset to PostgreSQL for further analysis

### 2. SQL-Based Business Analysis

Key business questions answered using PostgreSQL:

* Revenue comparison by gender
* Identification of high-spending customers who used discounts
* Top 5 highest-rated products
* Purchase behavior comparison by shipping type
* Spending analysis of subscribers vs. non-subscribers
* Products most dependent on discounts
* Customer segmentation (New, Returning, Loyal)
* Top products within each category
* Relationship between repeat purchases and subscriptions
* Revenue contribution by age group

### 3. Data Visualization (Power BI)

* Built an interactive dashboard to visualize revenue trends, customer segments, product performance, and subscription insights
* Enabled filtering for dynamic exploration of the data

---

## 📈 Key Insights

* Subscribers generate higher average revenue compared to non-subscribers
* Loyal customers contribute a significant portion of total revenue
* Certain products are heavily discount-dependent
* Express shipping customers tend to have higher purchase values
* Specific age groups drive the majority of sales

---

## 💡 Business Recommendations

* Promote subscription plans with exclusive benefits
* Implement customer loyalty programs to retain repeat buyers
* Optimize discount strategies to protect profit margins
* Highlight top-rated and best-selling products in marketing campaigns
* Use targeted marketing for high-value customer segments

## 👤 Author

**Prajowal Karki**

---

## ⭐ Acknowledgements

This project was developed for learning and portfolio purposes, demonstrating practical data analytics and business intelligence skills.
