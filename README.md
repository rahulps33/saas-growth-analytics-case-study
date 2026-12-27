# SaaS Growth Analytics – Business Intelligence & Growth Analysis

## Overview

This project explores user engagement and application usage patterns within a B2B SaaS business portal. Using SQL-based analysis of synthetic SaaS event data, the objective is to transform raw user activity logs into meaningful application sessions and derive insights that can support product engagement and growth decisions.

The project also includes a proposed Growth Department dashboard designed to communicate key business metrics and support data-driven decision-making.

## Objectives

- Analyse approximately 56K raw web-event records using SQL.
- Develop and validate a 10-minute inactivity-gap rule to group user activity into meaningful applications.
- Perform exploratory data analysis to understand user behaviour, role-based engagement and company distribution.
- Analyse application usage patterns and identify potential engagement opportunities.
- Define KPIs covering acquisition, retention, churn and unit economics.
- Design a B2B and B2C dashboard mockup for Growth Department reporting.

## Dataset

The project uses a synthetic SaaS dataset modelled on real-world business portal activity.

The dataset consists of three main tables:

| Table | Description |
|---|---|
| `requests_log` | Fact table containing user activity and request events. |
| `user_roles` | User role information. |
| `user_company` | User-company relationships and company fleet-size information. |

## Data Model & Schema

The analytical data model(star schema) uses `requests_log` as the central activity table, supported by user-role and user-company information.
```text
┌─────────────────┐ 1:M ┌─────────────────┐
│ user_roles       │     │ requests_log    │
│ user_id (PK)     │◄────┤ mapped_user_id │
│ roles (JSON)     │     │ timestamp       │
└─────────────────┘     │ context_*       │
                        └─────────────────┘
         ▲ 1:M
         │
┌─────────────────┐
│ user_company     │
│ user_id (PK)     │
│ company_id       │
│ fleet_size       │
└─────────────────┘
```
## Methodology

### 1. Exploratory Data Analysis

- Examined request volumes and user activity.
- Analysed timestamp distributions and activity patterns.
- Investigated user roles and company characteristics.
- Examined time gaps between consecutive requests.

### 2. Application Session Clustering

Implemented a 10-minute inactivity-gap rule using SQL window functions.

Requests from the same user are grouped into one application when the time difference between consecutive requests does not exceed 10 minutes. A new application is created when the gap exceeds this threshold.

### 3. Statistical Analysis and Validation

Analysed inter-request time-gap distributions to assess the suitability of the 10-minute threshold.

### 4. Business Insights and KPI Framework

Analysed application usage across user roles and company segments. Also developed a KPI framework covering acquisition, engagement, retention, churn and unit economics.

### 5. Dashboard Design

Created a static Growth Department dashboard mockup to illustrate how business and product metrics could be presented to decision-makers.

## Key Results

- Analysed 56,297 raw requests from 2,036 unique users.
- Identified 15,164 applications using the 10-minute clustering rule.
- Achieved a request-to-application compression ratio of approximately 3.71:1.
- Examined engagement patterns across user roles and company-size segments.
- Developed a KPI framework and dashboard mockup for growth analytics.

*Note: The KPI dashboard is a proposed reporting design. Metrics not directly calculated from the event dataset should be treated as illustrative rather than measured business results.*

## Technology Stack

- SQL
- Google BigQuery
- GitHub

## Repository Structure

```text
SaaS-Growth-Analytics-Case-Study/
│
├── dashboard_mockups/
│   └── growth_dashboard.pdf
│
├── docs/
│   ├── case-study-report.md
│   ├── images/
│   └── pdf/
│       └── case-study-report.pdf
│
├── sql/
│   ├── 01_eda_requests_log.sql
│   ├── 02_eda_user_roles.sql
│   ├── 03_eda_user_company.sql
│   ├── 04_session_clustering_view.sql
│   └── 05_support_queries.sql
│
└── README.md
```

## Project Report

For a detailed explanation of the methodology, SQL implementation, statistical analysis and business insights, see the full case study report.

- [View Case Study Report (PDF)](docs/pdf/case-study-report.pdf)
- [View Case Study Report (Markdown)](docs/case-study-report.md)
- [View Growth Dashboard Mockup](dashboard_mockups/growth_dashboard.pdf)

## Key Learnings

- Working with event-level data using SQL and BigQuery.
- Applying window functions and analytical techniques to sessionise user activity.
- Using statistical distributions to evaluate business rules.
- Analysing user engagement across roles and company segments.
- Translating technical analysis into business insights and dashboard requirements.
