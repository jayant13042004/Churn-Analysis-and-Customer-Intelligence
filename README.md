# Churn Analysis & Customer Intelligence

## Project Overview

An end-to-end data analytics project focused on understanding customer churn, identifying high-risk subscribers, analyzing customer behavior, and quantifying the financial impact of customer attrition in an OTT subscription platform.

The project integrates multiple relational datasets using SQL and Python to uncover churn patterns across subscription plans, contract types, geographical locations, customer demographics, and customer support interactions.

The objective is to transform raw customer data into actionable business intelligence that supports customer retention, revenue optimization, and data-driven decision-making.

## Business Objectives

- Identify customers with a high risk of churn.
- Understand the key factors influencing customer cancellations.
- Analyze churn across subscription plans, contract types, and geographical regions.
- Quantify revenue loss and Customer Lifetime Value (CLTV) erosion.
- Evaluate the relationship between customer support interactions and churn.
- Recommend targeted customer retention strategies.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Data processing and analysis |
| SQL | Relational data extraction |
| SQLite3 | Database connectivity |
| Pandas | Data manipulation and aggregation |
| NumPy | Numerical operations and feature engineering |
| Matplotlib | Data visualization |
| Seaborn | Statistical and behavioral visualization |
| Jupyter Notebook | Exploratory data analysis |
| PowerPoint | Executive reporting and business recommendations |

## Dataset Overview

The project uses a relational SQLite database, `customer_churn.db`, consisting of three interconnected tables.

### 1. Customer Data (`db_customer`)

Contains customer demographic and geographical information.

- Customer ID
- Name
- Country and state
- Gender
- Date of birth
- Interests
- Pincode

### 2. Subscription Data (`db_subscription`)

Contains subscription behavior and financial information.

- Customer ID
- Subscription start date
- Subscription type
- Renewal date
- Plan type
- Contract type
- Cancellation date and reason
- Monthly charges
- Customer Lifetime Value (CLTV)
- Churn score

### 3. Customer Support Data (`db_support`)

Contains customer service interactions and satisfaction information.

- Customer ID
- Complaint date
- Escalations
- Customer Satisfaction Score (CSAT)
- Customer comments

All three tables are linked using `customerid`.

## Project Workflow

```text
SQLite Database
       |
       v
SQL Data Extraction
       |
       v
Data Cleaning & Quality Checks
       |
       v
Data Integration
       |
       v
Feature Engineering
       |
       v
Exploratory Data Analysis
       |
       v
KPI & Revenue Impact Analysis
       |
       v
Data Visualization
       |
       v
Business Insights & Recommendations
```

### 1. Data Extraction

- Established a connection between Python and the SQLite database.
- Extracted relational tables using SQL queries.
- Imported data into Pandas DataFrames for further analysis.

### 2. Data Cleaning and Preprocessing

- Handled missing and null values.
- Standardized column names and data types.
- Selected relevant attributes.
- Performed data quality and consistency checks.
- Processed date-related columns.

### 3. Feature Engineering

- Calculated customer age and subscription tenure.
- Derived churn and retention indicators.
- Segmented customers into churn risk categories.
- Calculated revenue-related metrics.
- Transformed raw attributes into meaningful analytical features.

### 4. Exploratory Data Analysis (EDA)

- Customer demographic analysis.
- Subscription and contract-level churn analysis.
- Geographical churn analysis.
- Monthly churn trend analysis.
- Customer support and escalation analysis.
- Cancellation reason analysis.
- Revenue and customer lifetime value analysis.

### 5. Data Visualization

Used Matplotlib and Seaborn to visualize customer behavior, churn trends, subscription performance, risk segmentation, and financial impact.

### 6. Business Reporting

Translated analytical findings into actionable recommendations for customer retention, revenue protection, and subscription strategy optimization.

## Key Performance Indicators (KPIs)

| KPI | Description |
|---|---|
| Churn Rate | Churned customers / Total customers |
| Retention Rate | 1 − Churn rate |
| Plan-wise Churn | Churn rate by subscription plan |
| Geographical Churn | Churn rate by country and state |
| Contract-wise Churn | Churn rate by contract type |
| ARPU | Active subscription revenue / Active customers |
| Average Tenure | Average subscription duration |
| Revenue at Risk | Monthly charges of customers with churn scores above 70 |
| Revenue Loss | Monthly revenue lost due to churn |
| CLTV Lost | Lifetime value lost from churned customers |
| Escalation Rate | Total escalations / Total complaints × 100 |
| Average Complaints | Total complaints / Unique customers in support data |
| Support-Churn Association | Churn comparison between customers with and without escalations |

## Key Findings

| Metric | Result |
|---|---:|
| Overall Churn Rate | 28.6% |
| Customer Retention Rate | 71.4% |
| Monthly Contract Churn Rate | 55.6% |
| Annual Contract Churn Rate | 8.3% |
| Average Customer Tenure | 1,451 days |
| Average Revenue Per User | 18.8 |
| Total Monthly Revenue | 395 |
| Monthly Revenue Lost | 73.94 |
| Customer Lifetime Value Lost | 2,047 |
| Revenue Loss Percentage | Approximately 18.7% |
| Peak Churn Month | September 2024 |
| Most Affected State | Karnataka |

## Business Insights

- **Contract Duration:** Monthly-contract subscribers exhibited approximately 6.7 times higher churn than annual-contract subscribers, indicating a strong association between contract duration and customer retention.

- **Subscription Plans:** The Basic subscription plan contributed the largest share of customer churn. However, its financial impact should be evaluated separately from customer volume.

- **Geographical Patterns:** Karnataka emerged as the most affected state, suggesting the need for further investigation into regional customer experience, pricing, and service quality.

- **Churn Trends:** September 2024 recorded the highest churn activity, highlighting a potential period of increased customer dissatisfaction.

- **Revenue Impact:** Customer churn contributed to approximately 18.7% monthly revenue loss and a cumulative CLTV loss of 2,047.

- **Customer Support:** Complaint frequency, escalations, and customer satisfaction scores provide useful signals for identifying potentially dissatisfied subscribers.

## Strategic Recommendations

### 1. Contract Migration

Encourage monthly subscribers to transition to annual contracts through personalized offers, loyalty benefits, and subscription discounts.

### 2. Proactive Customer Retention

Prioritize customers with high and medium churn scores based on their lifetime value, subscription plan, and complaint history.

### 3. Regional Investigation

Investigate the elevated churn in Karnataka by examining pricing changes, technical issues, customer complaints, and competitor activity.

### 4. Subscription Plan Optimization

Evaluate the Basic subscription plan's pricing, features, and perceived customer value to identify potential cancellation drivers.

### 5. Customer Support Improvement

Prioritize unresolved complaints and escalated support interactions to improve customer satisfaction and reduce preventable churn.

### 6. Revenue Protection

Focus retention resources on high-value customers to minimize revenue leakage and maximize long-term customer lifetime value.

## Getting Started

### Install Dependencies

```bash
pip install numpy pandas matplotlib seaborn jupyter
```

### Run the Project

1. Clone or download the repository.
2. Ensure `customer_churn.db` is available in the appropriate directory.
3. Open the Jupyter Notebook.
4. Execute the notebook cells sequentially to reproduce the analysis.

## Business Applications

The analytical framework developed in this project can be applied across multiple industries:

- OTT and streaming platforms
- SaaS businesses
- E-commerce
- Fintech and banking
- Telecommunications
- Subscription-based businesses

## Future Enhancements

- Develop an interactive Power BI or Tableau dashboard.
- Build a machine learning model for customer churn prediction.
- Implement automated churn monitoring and alerts.
- Perform customer cohort analysis.
- Develop customer lifetime value prediction models.
- Evaluate retention campaigns through A/B testing.

## Conclusion

This project demonstrates how SQL, Python, exploratory data analysis, and business intelligence can be combined to solve a real-world customer retention problem.

By identifying high-risk customer segments, quantifying revenue loss, and uncovering behavioral patterns, the analysis provides a foundation for targeted retention strategies and improved business performance.

## Author

**Jayant Jagtap**

B.Tech | IIT Hyderabad

Interests: Data Analytics, Data Science, Artificial Intelligence & Business Intelligence

## Acknowledgements

Project concept and learning reference: Rishabh Mishra — Churn Analysis & Customer Intelligence.