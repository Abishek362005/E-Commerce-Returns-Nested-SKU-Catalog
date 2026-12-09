Project Overview

The E-Commerce Returns & Nested SKU Catalog project focuses on analyzing e-commerce product returns and refund data using Python.

The project involves raw marketplace data containing product information, nested JSON attributes, multiple currency formats, inconsistent product categories, and refund details.

The main purpose of this project is to understand product return patterns, analyze refund losses, standardize product information, and identify important insights through Exploratory Data Analysis (EDA) and data visualization.

Project Objectives

- Understand and analyze e-commerce return data.
- Standardize product SKU identifiers.
- Handle nested JSON product attributes.
- Extract product color and weight information.
- Normalize product prices into USD.
- Standardize product categories and return reasons.
- Identify missing and invalid refund values.
- Analyze duplicate product SKUs.
- Understand refund loss distribution.
- Identify products contributing to major refund losses.
- Analyze relationships between product categories, prices, and refunds.

 Dataset Description

The dataset contains 30 records and 6 columns related to e-commerce product returns.

Dataset Name: `marketplace_returns_raw.csv`

Dataset Attributes:

| Column Name | Description |
|---|---|
| sku_id | Product identification number |
| attributes_json | Product attributes in JSON format |
| list_price | Original product price |
| category_path | Product category information |
| return_reason | Reason for product return |
| refund_amt | Amount refunded to customers |

Technologies Used

- Python
- Pandas
- NumPy
- JSON
- Regular Expressions
- Matplotlib
- Seaborn

## Python Concepts

- JSON Deserialization
- List Comprehensions
- Dictionary Comprehensions
- String Manipulation
- Functions
- Lambda Functions
- Conditional Statements
- GroupBy Operations
- Data Transformation
- Currency Normalization
- Data Cleaning

Data Analysis

The project focuses on the following analytical areas:

1. Product Data Standardization**

Maintaining consistent product identifiers, attributes, categories, and product information.

2. Nested JSON Analysis**

Understanding and extracting structured product information stored in JSON format.

3. Currency Normalization**

Converting multiple currency formats into a common USD representation.

4. Return Reason Analysis**

Understanding different product return reasons and grouping them into standardized categories.

5. Refund Analysis**

Analyzing refund amounts, identifying invalid refunds, and preventing refunds from exceeding product prices.

6. Pareto Analysis (80/20 Rule)**

Identifying the products responsible for the majority of refund losses.

7. Category and Return Analysis**

Understanding the relationship between product categories and customer return reasons.

8. Price Segmentation**

Classifying products into Budget, Mid-Range, and Premium categories based on their prices.

 Data Visualization

The project uses Matplotlib and Seaborn to represent analytical results through:

- Pareto Cumulative Loss Chart
- Category Return Countplot
- Price vs Refund Scatterplot

These visualizations help understand refund distribution, product return trends, and relationships between product prices and refund amounts.

Expected Outcomes

- Improved product data consistency.
- Better understanding of e-commerce return patterns.
- Identification of major refund loss contributors.
- Insights into product category performance.
- Understanding of customer return reasons.
- Improved knowledge of Python-based data cleaning and EDA.
- Effective data interpretation through visualization.

 Conclusion

This project demonstrates the application of Python programming, data preprocessing, Exploratory Data Analysis, and data visualization in the e-commerce domain.

It provides insights into product returns, refund patterns, and SKU-level loss concentration, helping develop a better understanding of retail and e-commerce operations.
