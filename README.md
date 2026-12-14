# Customer Shopping Behavior Analysis

## Project Overview

This project explores customer shopping behavior to understand purchasing patterns, customer preferences, subscription trends, and revenue performance.

I implemented this end-to-end data analytics project using Python, PostgreSQL, and Power BI to strengthen my practical understanding of data cleaning, business analysis, and interactive dashboard development.

## Business Objectives

- Understand customer purchasing behavior.
- Identify high-performing product categories.
- Analyze customer spending across different age groups.
- Evaluate subscription and discount usage patterns.
- Understand customer loyalty and repeat purchases.
- Present actionable business insights through an interactive dashboard.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data processing and analysis |
| Pandas | Data cleaning and transformation |
| Jupyter Notebook | Exploratory data analysis |
| PostgreSQL | Database management and business analysis |
| SQL | Data querying and insight generation |
| Power BI | Interactive dashboard development |
| DAX | KPI calculations |

## Project Workflow

Raw Dataset → Data Cleaning → Data Transformation → PostgreSQL → SQL Analysis → Power BI Dashboard → Business Insights

## Data Cleaning and Preparation

- Explored the dataset and examined its structure.
- Handled missing review ratings using category-wise median imputation.
- Standardized column names for easier analysis.
- Created age groups for customer segmentation.
- Converted purchase frequency into numerical values.
- Prepared the cleaned dataset for SQL analysis.

## SQL Business Analysis

Used PostgreSQL to investigate business questions related to:

- Revenue contribution by gender and age group.
- Discount usage and customer spending.
- Highest-rated products.
- Shipping preferences and purchase amounts.
- Subscriber and non-subscriber spending.
- Customer loyalty and segmentation.
- Top-performing products within each category.
- Repeat purchasing behavior.

SQL concepts applied include aggregate functions, GROUP BY, CASE WHEN, subqueries, CTEs, and window functions.

## Power BI Dashboard

![Customer Behavior Dashboard](Dashboard.png)

The interactive dashboard provides an overview of customer behavior and sales performance.

### Key Performance Indicators

| KPI | Value |
|---|---:|
| Total Customers | 3,900 |
| Total Revenue | Approximately $233K |
| Average Purchase Amount | $59.76 |
| Average Review Rating | 3.75 |
| Subscription Rate | Approximately 27% |

### Dashboard Features

- Revenue and sales analysis by product category.
- Revenue and sales analysis by age group.
- Customer subscription distribution.
- Interactive gender, category, subscription, and shipping filters.
- Reset Filters button.
- Dynamic KPI cards.

## Key Business Insights

- Clothing is the leading product category in terms of revenue and purchase volume.
- Approximately 73% of customers are non-subscribers, indicating an opportunity to explore subscription conversion strategies.
- The average purchase amount is $59.76.
- Customer spending and purchase volume vary across age groups.

## Business Recommendations

- Prioritize inventory planning for high-performing product categories.
- Explore personalized subscription offers for non-subscribed customers.
- Develop targeted marketing campaigns based on customer segments.
- Evaluate discount effectiveness before expanding promotional campaigns.
- Encourage repeat purchases through customer loyalty programs.

## My Contributions and Customizations

While following a guided project, I focused on understanding the logic behind each stage and implementing the workflow myself.

I further customized the project by:

- Practicing and extending SQL-based business analysis.
- Redesigning the dashboard with a professional navy blue and teal theme.
- Adding a Total Revenue KPI using DAX.
- Implementing a Reset Filters button for improved usability.
- Testing dashboard interactions and dynamic KPI updates.

## Key Learnings

Through this project, I gained practical experience in connecting Python, PostgreSQL, and Power BI within a single analytical workflow.

It also helped me understand how raw customer data can be transformed into meaningful business insights and presented in a clear, interactive format.

## Acknowledgements

This project was inspired by Amlan Mohanty's end-to-end data analytics tutorial. I followed the learning resources to understand the workflow, implemented the analysis, and customized the dashboard to strengthen my practical skills.

- [Original YouTube Tutorial](https://youtu.be/5PrZvPeUw60)
- [Original GitHub Repository](https://github.com/amlanmohanty1/customer-trends-data-analysis-SQL-Python-PowerBI)

Credit goes to the original creator for the project concept and learning resources.

## Author

**Kanishka Verma**

B.Tech – Computer Science (Data Science)

Aspiring Data Analyst
