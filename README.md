# Customer Shopping Behavior Analysis

## 1. Project Overview

This project focuses on analysing customer shopping behaviour using transactional data from 3,900 purchase records across different product categories.

The objective is to understand customer purchasing patterns, spending behaviour, product preferences, discount usage, and subscription trends.

The project follows an end-to-end data analytics workflow using Python, PostgreSQL, and Power BI, transforming raw data into meaningful business insights and recommendations.

**Note:** I built the core workflow (cleaning, SQL queries, dashboard and presentation) by following the tutorial ["COMPLETE Data Analytics Portfolio Project in 6 EASY Steps"](https://www.youtube.com/watch?v=5PrZvPeUw60) by Amlan Mohanty. I then extended it by verifying the findings myself, including the gender revenue comparison, the subscriber and repeat-buyer analysis, and revised recommendations, and by fixing bugs in the script.

## Key Insights

- **Subscriptions show no spend uplift.** Subscribers and non-subscribers spend almost the same per purchase ($59.49 vs $59.87), and non-subscribers generate about 73% of total revenue ($170,436 of $233,081).
- **Discounts are heavily used on certain items.** Hats, sneakers, coats, sweaters and pants have discount rates of 47-50%, which is a margin risk worth reviewing.
- **Differences between groups are small.** Express vs Standard shipping differs by about $2 per purchase, and revenue across the four age groups ranges only from $55,763 to $62,143. These differences were not tested for statistical significance.
- **Repeat buying is high regardless of subscription.** About 91% of subscribers and 88% of non-subscribers are repeat buyers (more than five previous purchases).

## 2. Dataset

customer_shopping_behavior.csv.xlsx (public Kaggle dataset, "Customer Shopping Trends Dataset")

**Dataset Summary:**
- Total Records: 3,900
- Total Columns: 18
- Missing Values: 37 in the Review Rating column

**Key Features:**
- Customer demographics: Age, Gender, Location, Subscription Status.
- Purchase information: Item Purchased, Category, Purchase Amount, Season, Size, Color.
- Shopping behaviour: Discount Applied, Promo Code Used, Previous Purchases, Frequency of Purchases, Review Rating, Shipping Type.

## 3. Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis and processing |
| Pandas | Data manipulation and cleaning |
| PostgreSQL | Database management and SQL analysis |
| SQLAlchemy | Python-PostgreSQL connection |
| pgAdmin | SQL query execution |
| Power BI | Interactive dashboard creation |
| Gamma | Project presentation |

## 4. Project Workflow

### Step 1: Data Loading & Exploration (Python)

- Imported the dataset using Pandas.
- Examined the dataset structure using `df.info()`.
- Generated descriptive statistics using `df.describe()`.
- Identified missing values and explored data distributions.

### Step 2: Data Cleaning & Transformation

- Identified 37 missing values in the Review Rating column.
- Imputed missing ratings using the median rating of each product category.
- Renamed columns using snake_case for consistency.
- Created an `age_group` column by categorising customer ages.
- Created a `purchase_frequency_days` column to convert purchase frequencies into numerical day intervals.
- Checked redundancy between `discount_applied` and `promo_code_used` and dropped the redundant `promo_code_used` column.

### Step 3: Database Integration (PostgreSQL)

- Connected Python to PostgreSQL using SQLAlchemy.
- Loaded the cleaned Pandas DataFrame into the `customer_behavior` database.
- Stored the cleaned dataset in the `customer` table.
- Verified the data before performing SQL analysis.

### Step 4: SQL Business Analysis

Performed 10 SQL analyses to answer business-related questions:

1. Revenue by Gender
2. High-Spending Customers Using Discounts
3. Top 5 Products by Average Rating
4. Standard vs. Express Shipping Comparison
5. Subscribers vs. Non-Subscribers
6. Products with the Highest Discount Rates
7. Customer Segmentation (New, Returning, Loyal)
8. Top 3 Most Purchased Products per Category
9. Repeat Buyers and Subscription Status
10. Revenue Contribution by Age Group

SQL concepts used included:
- SELECT and WHERE
- GROUP BY and ORDER BY
- Aggregate Functions (COUNT, SUM, AVG)
- CASE Statements
- Subqueries
- Common Table Expressions (CTEs)
- Window Functions

### Step 5: Power BI Dashboard

Developed an interactive dashboard to visualise customer shopping behaviour and key business metrics.

**Dashboard KPIs:**
- Number of Customers: 3.9K
- Average Purchase Amount: $59.76
- Average Review Rating: 3.75

**Visualisations:**
- Customer distribution by subscription status.
- Revenue by product category.
- Sales by product category.
- Revenue by age group.
- Sales by age group.

**Interactive Filters:**
- Subscription Status
- Gender
- Product Category
- Shipping Type

## 5. Key Results & Findings

The following findings were obtained from PostgreSQL queries and Power BI analysis.

### 1. Revenue by Gender

- Male customers generated total revenue of **$157,890**.
- Female customers generated total revenue of **$75,191**.

Male customers contributed a higher share of the recorded revenue. This largely reflects the larger number of male customers in the dataset; compare average spend per customer before drawing conclusions.

### 2. High-Spending Discount Users

Identified **839 purchase records** where customers used discounts while spending at or above the overall average purchase amount.

### 3. Top 5 Products by Average Rating

| Product | Average Rating |
|---|---:|
| Gloves | 3.86 |
| Sandals | 3.84 |
| Boots | 3.82 |
| Hat | 3.80 |
| Skirt | 3.78 |

Gloves received the highest average rating.

### 4. Shipping Type Comparison

| Shipping Type | Average Purchase Amount |
|---|---:|
| Standard | $58.46 |
| Express | $60.48 |

Express shipping customers had a slightly higher average purchase amount.

### 5. Subscribers vs. Non-Subscribers

| Metric | Subscribers | Non-Subscribers |
|---|---:|---:|
| Total Records | 1,053 | 2,847 |
| Average Spend | $59.49 | $59.87 |
| Total Revenue | $62,645 | $170,436 |

Non-subscribers contributed higher total revenue, while the average purchase amounts of both groups were relatively close.

### 6. Top 5 Discount-Dependent Products

| Product | Discount Rate |
|---|---:|
| Hat | 50.00% |
| Sneakers | 49.66% |
| Coat | 49.07% |
| Sweater | 48.17% |
| Pants | 47.37% |

Hat had the highest percentage of discounted purchases.

### 7. Customer Segmentation

| Customer Segment | Number of Customers |
|---|---:|
| Loyal | 3,116 |
| Returning | 701 |
| New | 83 |

Segments are based on previous purchases: New = 1, Returning = 2-10, Loyal = 11 or more. Loyal is the largest group (about 80% of customers) because a cutoff of 10 places most customers in it. Tighter cutoffs would separate customers more usefully.

### 8. Top Purchased Products by Category

| Category | Product | Total Orders |
|---|---|---:|
| Accessories | Jewelry | 171 |
| Accessories | Sunglasses | 161 |
| Accessories | Belt | 161 |
| Clothing | Blouse | 171 |
| Clothing | Pants | 171 |
| Clothing | Shirt | 169 |
| Footwear | Sandals | 160 |
| Footwear | Shoes | 150 |
| Footwear | Sneakers | 145 |
| Outerwear | Jacket | 163 |
| Outerwear | Coat | 161 |

### 9. Repeat Buyers and Subscription Status

Among records classified as repeat buyers with more than five purchases:

- Non-subscribers: 2,518
- Subscribers: 958

About 91% of subscribers (958 of 1,053) and 88% of non-subscribers (2,518 of 2,847) are repeat buyers, so subscription status makes little difference to repeat buying.

### 10. Revenue by Age Group

| Age Group | Total Revenue |
|---|---:|
| Young Adult | $62,143 |
| Middle-Age | $59,197 |
| Adult | $55,978 |
| Senior | $55,763 |

Young Adults contributed the highest total revenue among the age groups.

## 6. Power BI Dashboard

An interactive Power BI dashboard was developed to present the findings visually.

**Dashboard Highlights:**
- Customer and purchase KPIs.
- Subscription distribution.
- Category-wise revenue and sales.
- Age-group revenue and sales analysis.
- Interactive slicers for customer segmentation.

**Dashboard Preview:**

![Customer Behavior Dashboard](https://github.com/mohammedaaqibmohiuddin07/Customer_behavior_Analysis/blob/176324aa7eedee9c0e4e06a5a08f7765dd1e7284/Screenshot%202026-11-12%20011251.png)

## 7. Business Recommendations

Based on the analysis, the following recommendations were identified:

**1. Test before expanding subscriptions**

Subscribers do not spend more than non-subscribers, so run a small A/B test on subscription benefits before investing in promotion.

**2. Audit the discount policy**

Nearly half of purchases of hats, sneakers and coats use a discount. Measure whether discounts increase volume or only reduce margin.

**3. Build loyalty on purchase frequency**

Subscription status does not predict repeat buying, so reward frequency of purchase rather than membership alone.

**4. Feature top-rated and top-selling products**

Highlight items such as gloves, sandals, jewelry and blouses in marketing campaigns.

**5. Treat shipping and age-group differences as low priority**

The gaps are small and untested, so confirm them with a statistical test before targeting campaigns around them.

## 8. Project Deliverables

- Python data analysis and cleaning script.
- Cleaned customer shopping dataset.
- PostgreSQL database and SQL queries.
- Interactive Power BI dashboard (`.pbix`).
- Gamma presentation (PPT).

## 9. How to Run the Project

### Prerequisites

- Python 3.x
- PostgreSQL
- pgAdmin
- Power BI Desktop

### Step 1: Clone the Repository

```bash
git clone https://github.com/mohammedaaqibmohiuddin07/Customer_behavior_Analysis.git
```

Navigate to the project directory:

```bash
cd Customer_behavior_Analysis
```

### Step 2: Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

### Step 3: Install Dependencies

```bash
pip install pandas numpy sqlalchemy psycopg2-binary openpyxl
```

### Step 4: Run Python Analysis

```bash
python customer_shopping_behavior_analysis.py
```

### Step 5: Configure PostgreSQL

- Start the PostgreSQL server.
- Create a database named `customer_behavior`.
- Update the database connection credentials in the Python script.
- Execute the Python script to load the cleaned dataset into the PostgreSQL database.

### Step 6: Execute SQL Queries

- Open pgAdmin.
- Connect to the `customer_behavior` database.
- Open Query Tool.
- Execute the SQL analysis queries against the `customer` table.

### Step 7: Open the Power BI Dashboard

- Open Power BI Desktop.
- Load the project `.pbix` file.
- Refresh the data connection if required.
- Explore the dashboard using the interactive slicers and filters.

### Step 8: Review the Presentation

Open Customer-Shopping-Behavior-Analysis.pptx to review the analysis process, key findings, dashboard and business recommendations.

## 10. Conclusion

This project demonstrates a complete data analytics workflow, from raw data preparation to business intelligence reporting.

By combining Python, PostgreSQL, SQL, and Power BI, the project transforms customer shopping data into meaningful insights about revenue, product performance, subscription behaviour, customer segmentation, and purchasing trends.

It demonstrates practical skills in data cleaning, exploratory data analysis, database management, SQL querying, data visualisation, and communicating analytical findings.

---

**Author:** Mohammed Aaqib Mohiuddin
**Project:** Customer Shopping Behavior Analysis  
**Domain:** Data Analytics  
**Technologies:** Python | Pandas | PostgreSQL | SQL | Power BI | Gamma
