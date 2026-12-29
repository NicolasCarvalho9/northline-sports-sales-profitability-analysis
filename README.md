# Northline Sports – Sales and Profitability Analysis

## Project Overview

Northline Sports is a fictional Canadian sporting goods retailer
operating through physical retail locations and online sales channels.

This project investigates a reported discrepancy between revenue
growth and gross profit growth from January 2023 to December 2025.

The objective is to identify the reasons behind the lag between profits and 
revenue and determine whether our situation is problematic and needs further action.


## Business Objectives

- Evaluate gross profit margins from 2023 to 2025
- Understand product categories by revenue and profit growth rates
- Comparison of online vs. in-store metrics.
- Investigate relationships of product mixes
- Analyze Northline's cost of goods from 2023 to 2025
- Deliver measurable recommendations based on the findings of our analysis


## Tools and Technologies

| Tool | Purpose |
|------|--------:|
| Google Sheets | Data examination |
| Google Docs | Documentation |
| dbdiagram.io | Table relationship coding/mapping |
| DBML | Database table definition/coding |
| PostgreSQL | Data cleaning and analysis |
| DBDelve | Database management and querying |
| Tableau | Data visualization and dashboard creation |
| GitHub | Project documentation |

## Project Details

- Industry: Sporting Goods Retail
- Market: Canada
- Analysis Period: 2023–2025
- Currency: CAD
- Data Source: Synthetic retail dataset
- Project Status: In Progress

## Project Progress

| Phase | Title | Status |
|-------|-------|-------:|
| 01 | Business Understanding | Complete |
| 02 | Data Acquisition and Understanding | In-Progress |

## Phase 1 – Business Understanding

Established the business problem, analytical objectives,
project scope, financial metrics and investigation questions.

## Scope of Analysis

**In Scope**

- 2023-2025 Northline Sports data
- Business data from Northline Sports Canada
- In-store sales, online sales
- Gross profit, Gross revenue, Gross profit margins, Gross profit growth rate, Gross revenue growth rate, net sales, cost of goods sold
- Discounts, returns, product mix, merchandise costs, sales channels mix

**Out of Scope**

- Data outside 2023-2025
- Northline's overall net income
- External economic influences
- Future performance
- Marketing expenditure and effectiveness

## Key Performance Indicators
| Indicator|
|----------|
| Gross sales |
| Total discounts |
| Total returns |
| Net sales |
| Cost of goods sold (COGS) |
| Gross profit |
| Gross profit margin |
| Gross sales growth rate |
| Net sales growth rate |
| Gross profit growth rate |
| Discount rate |
| Return rate |


### Documentation

- [Analysis Brief](01-business-understanding/Northline_Analysis_Brief.pdf)
- [Financial Metric Dictionary](01-business-understanding/Financial_Metric_Dictionary.pdf)
- [Business_questions](01-business-understanding/Business_questions)

## Phase 2 - Data Acquisition and Understanding

This phase involves documenting primary and foreign keys and establishing table
relationships for the Northline database. This is a must-complete procedure before
uploading the data to PostgreSQL.

### Dataset Overview

| Metric | Value |
|--------|------:|
| Total Tables | 12 |
| Total Records | 
| Customer Orders | 
| Unique Products |
| Physical Stores |
| Sales Channels |
| Analysis Period |

## Database Structure

| Database Component | Total |
|--------------------|------:|
| Tables | 12 |
| Primary Keys | 12 |
| Foreign Keys | 12 |
| Composite Keys | 2 |
| Nullable Foreign Keys | 3 |
| Foreign Key Relationship | 12 |

## Table Relationship Diagram (ERD)

The following relationship diagram was created inside dbdiagram.io 
using DBLM to define the structure of the Northline Sports database.

![Northline Sports Table Relationship Diagram](02-dataset-documentation/Northline_ERD.png)


### Documentation

- [Dataset Familiarization](02-dataset-documentation/Dataset_Familiarization.pdf)
- [Database Structure and Table Relationships](02-dataset-documentation/Database_Structure_and_Table_Relationships.pdf)
- [DBML Code](02-dataset-documentation/Northline_ERD.dbml)
- [Northline Sports Table Relationship Diagram (PDF)](02-dataset-documentation/Northline_ERD.pdf) 

## Author

Nicolas Carvalho

Aspiring Data Analyst | Honours Philosophy Graduate

Wilfrid Laurier University
