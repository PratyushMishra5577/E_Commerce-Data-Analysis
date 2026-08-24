# 🛒 E-Commerce Data Analysis

An end-to-end **Exploratory Data Analysis (EDA)** project on e-commerce transaction data using Python. The project focuses on understanding sales performance, profitability, customer behavior, discount strategies, payment preferences, sales channels, and delivery performance.

---

## 📌 Project Overview

The goal of this project is to analyze e-commerce transaction data and extract meaningful **business insights** from raw data.

The project covers the complete data analysis workflow:

- Data Cleaning
- Data Validation
- Exploratory Data Analysis
- Univariate Analysis
- Bivariate Analysis
- Correlation Analysis
- Business Insights
- Business Recommendations

The analysis helps identify what drives sales, what affects profitability, how customers behave, and where the business can improve its performance.

---

## 🗂️ Dataset

The dataset contains **1,800 e-commerce orders** after data cleaning.

### Key Features

| Column | Description |
|---|---|
| Order ID | Unique order identifier |
| Customer ID | Unique customer identifier |
| Order Date | Date when the order was placed |
| Customer Age | Age of the customer |
| Gender | Customer gender |
| City | Customer city |
| Category | Product category |
| Brand | Product brand |
| Quantity | Number of units ordered |
| Sales | Revenue generated from the order |
| Cost | Cost associated with the order |
| Profit | Profit generated from the order |
| Discount | Discount applied to the order |
| Customer Rating | Customer rating |
| Delivery Days | Number of days required for delivery |
| Payment Mode | Payment method used |
| Sales Channel | Channel through which the order was placed |
| Order Status | Current status of the order |

---

## 🧹 Data Cleaning

The raw dataset was cleaned and prepared before performing analysis.

### Cleaning steps included:

- Handling missing values
- Removing duplicate records
- Detecting inconsistent categorical values
- Standardizing text values
- Converting `Sales` into numeric format
- Converting `Order_Date` into datetime format
- Handling invalid/missing numerical values
- Validating the final dataset

### Final Data Quality

- **Missing values:** 0
- **Duplicate rows:** 0
- **Cleaned records:** 1,800

---

## 📊 Exploratory Data Analysis

### Univariate Analysis

Analyzed individual variables using:

- Histograms
- Box plots
- Count plots
- Bar charts

Variables analyzed include:

- Sales
- Profit
- Quantity
- Customer Age
- Discount
- Customer Rating
- Delivery Days
- Gender
- City
- Category
- Brand
- Payment Mode
- Sales Channel
- Order Status

### Bivariate Analysis

Relationships between important variables were analyzed using:

- Scatter plots
- Bar charts
- Grouped comparisons
- Cross-tabulations

Key relationships include:

- Sales vs Profit
- Discount vs Profit
- Category vs Sales
- Category vs Profit
- Category vs Quantity
- Category vs Customer Rating
- Category vs Discount
- Category vs Delivery Days
- Payment Mode vs Category
- Sales Channel vs Category
- Order Status vs Category
- Brand vs Sales
- Brand vs Profit
- Year vs Sales
- Month vs Sales
- Year vs Profit
- Month vs Profit

### Correlation Analysis

A correlation heatmap was used to identify relationships between numerical variables.

---

# 🔎 Key Business Insights

### 💰 Sales & Profitability

- **Fashion** generated the highest total sales.
- **Electronics** generated the highest total profit.
- High sales do not necessarily result in high profitability.

### 🏷️ Discount Strategy

- Higher discount levels are associated with lower profitability.
- Some heavily discounted transactions generated significant losses.
- Discount strategy should therefore be evaluated carefully.

### 📱 Sales Channels

- **Marketplace** is the dominant sales channel.
- Mobile App and Website contribute comparatively fewer orders.
- The business has significant dependence on marketplace-generated sales.

### ⭐ Customer Satisfaction

- Customer ratings are mainly concentrated between **3.0 and 4.3**.
- Ratings are relatively consistent across product categories.
- Very low ratings are comparatively uncommon.

### 🚚 Delivery Performance

- **5-day delivery** is the most common delivery duration.
- Delivery performance is relatively stable across categories.
- Longer delivery durations occur less frequently.

### 📦 Order Fulfillment

- **Delivered** orders dominate the dataset.
- Cancelled orders represent a smaller portion of total orders.
- Cancellation reasons should be monitored to identify avoidable cancellations.

### 🏷️ Brand Performance

- **UrbanX** has the highest sales among the known brands.
- **Nova** generates the highest total profit.
- The highest-sales brand is not necessarily the most profitable brand.

---

# 💡 Business Recommendations

Based on the analysis, the following recommendations can be considered:

1. **Optimize discount strategies**  
   Introduce category- or margin-based discount limits to reduce loss-making transactions.

2. **Focus on profitability, not only revenue**  
   Evaluate categories using both sales and profit before making strategic decisions.

3. **Strengthen direct sales channels**  
   Improve website and mobile app engagement to reduce dependence on marketplaces.

4. **Investigate high-loss orders**  
   Analyze high-sales but negative-profit transactions to identify the underlying causes.

5. **Monitor cancelled orders**  
   Analyze cancellation reasons related to inventory, payment, logistics, and customer behavior.

6. **Maintain delivery consistency**  
   Monitor longer delivery times and identify potential logistics bottlenecks.

7. **Track brand-level profitability**  
   Evaluate brands using sales, profit, order volume, and profitability rather than sales alone.

---

## 🛠️ Tools & Technologies

- **Python**
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Jupyter Notebook** – Analysis environment

---

## 📁 Project Structure

```text
E-Commerce-Data-Analysis/
│
├── 📁 data/
│   ├── E-Commerce Raw.csv
│   └── E-Commerce Cleaned.csv
│
├── 📁 notebooks/
│   ├── 01_Data_Cleaning.ipynb
│   └── 02_EDA_Analysis.ipynb
│
└── 📄 README.md
