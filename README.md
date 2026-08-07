# E-Commerce Analytics Pipeline

An end-to-end data analytics project built with Python (pandas, matplotlib) 
and SQL (SQLite), analysing a messy e-commerce orders dataset.

## What this project does

- Profiles raw data to identify quality issues (nulls, duplicates, inconsistent casing)
- Cleans the dataset using pandas (465 → 452 rows after removing 13 duplicates)
- Answers business questions using both SQL queries and pandas
- Applies SQL window functions (ROW_NUMBER, RANK, LAG, running totals)
- Visualises findings in a 3-chart dashboard

## Business questions answered

1. Which product category generates the most revenue?
2. How does revenue trend over time?
3. What is the order status breakdown?
4. How do top orders rank by revenue within each category?
5. What does cumulative revenue look like across the year?

## Key findings

- **Electronics** is the top revenue category (~$19k), nearly 3x higher than 
  the lowest (Home & Kitchen ~$7k)
- **60% of orders** completed successfully; 21% cancelled
- **Revenue was stable** Jan–Aug 2025 (~$8k–$11k/month), June was peak month
- **Total revenue** across 452 clean orders: $74,510.68
- **Data quality issues found:** mixed date formats and inconsistent casing 
  in raw data — both fixed in the cleaning step

## Tech stack

- Python 3 (pandas, matplotlib, sqlite3)
- SQL (SQLite via Python)
- Google Colab
- Dataset: synthetic e-commerce orders (465 rows, 9 columns)

## Project structure

## Sprint 2 — Cloud Analytics Pipeline (AWS)

Rebuilt the Sprint 1 pipeline on AWS infrastructure: S3 → Athena → boto3 → Glue → Lambda → Amazon Quick (formerly QuickSight)

**Sprint 2 Notebook:** Ecommerce_Analytics_Pipeline_Sprint2_AWS.ipynb https://colab.research.google.com/drive/13hY_Rf65jh-15Ay_7nC0vEqu2sRlv6kl?usp=drive_link

**What's new:**
- Cloud storage (S3) replacing local CSV files
- SQL queries directly on data stored in Amazon S3 using Athena — no database import step
- Automated schema discovery (Glue Crawler)
- Serverless, credential-free query execution (Lambda + IAM roles)
- Interactive cloud BI dashboard (Amazon Quick)

**Key skills demonstrated:** boto3, IAM security practices, asynchronous query handling, error-handling design, serverless architecture, cloud BI tools
