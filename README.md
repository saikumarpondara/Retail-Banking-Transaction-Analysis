# Retail Banking Transaction Analysis (SQL)

## Project Overview

Retail Banking Transaction Analysis is a SQL-based data analytics project built using **MySQL**. The project explores customer profiles, banking accounts, branch activity, transactions, loans, loan repayments, and card usage to understand how customers use banking products and how banking operations perform.

The analysis is organized into business-focused modules and uses SQL queries to summarize data, compare customer segments, identify transaction patterns, and examine loan repayment behaviour.

## Objectives

- Analyze customer demographics, income, credit scores, and customer segments.
- Understand account types, balances, interest rates, and branch activity.
- Examine transaction volumes, values, channels, and monthly trends.
- Evaluate loan distribution, outstanding balances, and repayment delays.
- Analyze card ownership, card limits, outstanding balances, and reward points.
- Demonstrate practical SQL skills through business-oriented questions.

## Tools and Technologies

- **Database:** MySQL
- **Query Language:** SQL
- **Environment:** MySQL Workbench (or another MySQL-compatible SQL client)

## Database Schema

The database contains seven related tables:

| Table | Description |
|---|---|
| `CUSTOMERS` | Customer details, demographics, KYC status, segment, income, and credit score |
| `BRANCHES` | Branch names, locations, regions, opening dates, and employee counts |
| `ACCOUNTS` | Customer accounts, account types, balances, interest rates, and status |
| `TRANSACTIONS` | Transaction dates, types, amounts, channels, descriptions, and status |
| `LOANS` | Loan types, principal amounts, interest rates, tenure, and outstanding balances |
| `LOAN_PAYMENT` | Scheduled and paid amounts, penalties, payment methods, and late-payment details |
| `CARDS` | Card types, limits, outstanding balances, reward points, and networks |

### Table Relationships

- A customer can have multiple accounts.
- A branch can maintain multiple accounts.
- An account can have multiple transactions.
- An account can have multiple cards.
- A customer can have multiple loans.
- A branch can issue or manage multiple loans.
- A loan can have multiple payment records.

## Project Modules and Business Questions

### 1. Customer Profile and Segmentation

- How many customers belong to each customer segment?
- What are the average income and credit score by segment?
- How are customers distributed by gender?
- Which cities have the highest number of customers?
- How does average credit score vary by KYC status?
- What is the active versus inactive customer distribution?
- How are customers distributed across credit-score bands?

### 2. Account Usage and Branch Activity

- How many accounts exist under each account type?
- What is the average balance by account type?
- How do active and closed accounts compare?
- Which branches hold the highest total account balance?
- How do interest rates vary across account types?
- Which accounts have the highest transaction counts?
- Which customers hold multiple accounts?

### 3. Transaction Patterns

- What are the transaction counts and total amounts by transaction type?
- Which channels have the highest transaction activity?
- What are the average and maximum transaction amounts?
- Which transaction descriptions occur most frequently?
- How does transaction volume change month by month?
- Who are the top customers by total transaction value?
- What percentage of transactions are completed, failed, or pending?
- How does transaction activity differ across customer segments?

### 4. Loan Performance and Repayment Behaviour

- How many loans exist under each loan type?
- What is the total principal amount disbursed by loan type?
- How do interest rates vary across loan types?
- What are the most common loan purposes?
- How are loans distributed by status?
- Which loans have delayed repayments?
- What are the total penalties and average days late by loan type?
- How does late-payment behaviour vary across branches?
- Which payment methods are used most frequently?
- What is the average repayment percentage by loan type?

### 5. Card Usage and Product Engagement

- How many cards exist under each card type?
- What are the average card limits and outstanding balances?
- How do active and inactive cards compare?
- Which card networks have the highest average reward points?
- What is the average credit utilization percentage by card type?
- Which customers hold multiple banking products?
- Who are the top customers by card reward points?
- How does card ownership vary by account type?

## SQL Skills Demonstrated

- Database and table creation
- Primary keys and foreign key relationships
- Data type handling and date conversion
- Data exploration using `COUNT()` and `DISTINCT`
- Filtering with `WHERE`
- Sorting with `ORDER BY`
- Grouping with `GROUP BY` and `HAVING`
- Aggregate functions: `SUM()`, `AVG()`, `MIN()`, and `MAX()`
- Joins: `INNER JOIN` and `LEFT JOIN`
- Subqueries
- Conditional logic using `CASE`
- Conditional aggregation
- Date formatting using `DATE_FORMAT()`
- Null handling using `NULLIF()`
- Result limiting using `LIMIT`

## Repository Structure

```text
Retail-Banking-Transaction-Analysis/
│
├── SQL_PROJECT.sql
└── README.md
```

If you add source datasets or query-result screenshots later, include them in clearly named folders and update this section.

## How to Run the Project

1. Install MySQL Server and open MySQL Workbench or another MySQL client.
2. Review `SQL_PROJECT.sql` before executing it.
3. Create or select the database and create the required tables.
4. Import or insert the data into all seven tables. The SQL file provided for this project contains table definitions and analysis queries, but does not include the source data or INSERT statements.
5. Check that the tables contain data and that the foreign-key relationships are valid.
6. Execute the analysis queries module by module.
7. Review the query outputs to identify patterns and answer the business questions.

> **Important setup note:** Review the account-table setup section before running the full script. It contains a `DROP TABLE ACCOUNTS` statement, and the supplied file does not recreate that table afterward. Do not execute the drop statement unless you intentionally want to delete the table and have a plan to recreate it. Run the analysis queries only after all required tables and data are available.

## Expected Business Value

The queries are designed to help a banking team investigate:

- Customer segment composition and credit-score distribution.
- Account balances and branch-level activity.
- Transaction trends, channel usage, and transaction status.
- Loan exposure, repayment performance, and late-payment patterns.
- Card engagement, reward points, and credit utilization.

These are analysis areas the project investigates. Actual findings and recommendations should be added after reviewing the results produced by the SQL queries.

## Future Enhancements

- Build a Power BI dashboard using the SQL analysis outputs.
- Add more advanced SQL analysis using Common Table Expressions (CTEs) and window functions.
- Add validated source datasets and document their origin.
- Include query-result screenshots and data-driven business recommendations.

## Author

**Pondara Sai Kumar**

Data Analyst Aspirant | SQL | MySQL | Data Analysis
