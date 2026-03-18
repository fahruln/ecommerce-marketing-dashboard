# E-Commerce Marketing Analytics Dashboard

## Executive Summary

This analysis reveals that marketing performance is highly uneven across channels and campaign objectives.

- Reactivation campaigns are the strongest revenue driver
- Affiliate and Paid Search deliver the highest return
- Social campaigns underperform significantly despite investment

These findings suggest that reallocating marketing budget toward high-performing channels could significantly improve overall ROI.

## Project Overview

This project analyzes e-commerce revenue performance and marketing campaign effectiveness using an interactive Power BI dashboard.

The goal of this project is to help stakeholders understand overall revenue trends, identify the most effective marketing campaigns, and evaluate the contribution of different marketing channels.

The dashboard provides both an executive-level overview and deeper marketing campaign analysis to support data-driven decision making.

---

# Business Questions

This project aims to answer several key business questions:

- How is overall e-commerce revenue performing over time?
- Which product categories generate the most revenue?
- Which marketing channels contribute the most to revenue?
- Which campaign objectives perform the best?
- Do campaigns with higher predicted uplift generate higher revenue?

---

# Dataset

The dataset simulates a modern e-commerce analytics environment and contains multiple related tables.

Main tables include:

**Fact Tables**

- Transactions
- Events

**Dimension Tables**

- Customers
- Products
- Campaigns
- Date

The dataset contains simulated customer interactions including browsing, clicks, cart activity, and purchases, enabling realistic marketing analytics and campaign analysis.

---

# Data Model

The project uses a **star schema data model** to improve analytical performance and maintain clean relationships between tables.

Fact Tables

- Transactions
- Events

Dimension Tables

- Customers
- Products
- Campaigns
- Date

This structure enables flexible analysis across multiple business dimensions such as product category, marketing channel, and campaign objective.

### Data Model Diagram

![Data Model](screenshots/data_model.png)

---

# Key Metrics

The dashboard tracks several core e-commerce KPIs:

**Business KPIs**

- Total Revenue
- Total Transactions
- Total Customers
- Average Order Value (AOV)
- Refund Rate

**Marketing Campaign KPIs**

- Campaign Revenue
- Campaign Transactions
- Average Revenue per Campaign
- Average Expected Uplift

These metrics help evaluate both overall business performance and marketing effectiveness.

---

# Dashboard Pages

## 1. Executive Overview

This page provides a high-level view of overall business performance.

Key components include:

- Revenue trend over time
- Revenue distribution by product category
- Revenue distribution by marketing channel
- Core business KPIs

This page is designed for executives who need a quick overview of company performance.

---

## 2. Marketing Campaign Performance

This page focuses on evaluating marketing campaign effectiveness.

Key analyses include:

- Revenue by campaign objective
- Revenue contribution by marketing channel
- Top performing campaigns
- Campaign efficiency analysis using a revenue vs expected uplift matrix

The scatter plot helps evaluate whether campaigns with higher predicted uplift actually generate higher revenue.

---

## 3. Marketing Insights Summary

This page summarizes key findings derived from the dashboard analysis.

Insights are organized into:

- Revenue insights
- Channel insights
- Campaign effectiveness insights

This section translates analytical results into business understanding.

---

# Key Business Insights

Several important insights were identified through this analysis:

- Marketing campaigns generated **6.68M in revenue**, representing a significant portion of total sales.
- **Reactivation campaigns** produce the highest revenue among campaign objectives.
- **Affiliate and Paid Search channels** contribute the largest share of campaign-driven revenue.
- **Social campaigns generate the lowest revenue** among marketing channels.
- Campaigns with higher **expected uplift generally produce higher revenue**, suggesting the uplift model aligns with real performance.

---

# Business Recommendations

Based on the analysis, several recommendations can be proposed:

1. Increase investment in **Reactivation campaigns**, as they generate the highest revenue.
2. Prioritize **Affiliate and Paid Search channels**, which contribute the largest share of marketing-driven revenue.
3. Re-evaluate the performance of **Social campaigns**, which currently produce lower revenue.
4. Continue using the **uplift prediction model** for campaign targeting, as higher predicted uplift correlates with higher revenue outcomes.

---

# Business Impact

If these recommendations are implemented:

- Marketing ROI can be improved by focusing on high-performing channels
- Customer retention strategies can drive higher revenue at lower cost
- Inefficient ad spend (e.g., Social campaigns) can be reduced or optimized

---

# Project Workflow

The project followed a structured analytics workflow:

**1. Data Understanding**
Explore the dataset to understand transactions, customer behavior, and marketing campaigns.

**2. Data Modeling**
Design a star schema model with fact and dimension tables.

**3. Data Cleaning & Transformation**
Clean and transform data using Power Query.

**4. Data Analysis**
Create DAX measures to calculate KPIs and campaign performance metrics.

**5. Dashboard Development**
Build interactive dashboards to visualize key metrics and trends.

**6. Insight Generation**
Interpret analytical results and summarize findings into actionable business insights.

---

# Tools Used

- Power BI – dashboard development and data modeling
- Power Query – data cleaning and transformation
- DAX – KPI calculations and analytical measures

---

# Key Skills Demonstrated

This project demonstrates several important data analyst skills:

- Data modeling using star schema
- Data cleaning and transformation
- DAX measure development
- Business KPI analysis
- Dashboard design and data visualization
- Marketing performance analysis
- Data storytelling and insight communication

---

# Dashboard Preview

Executive Overview
![Executive Overview](screenshots/executive_overview.png)

Marketing Campaign Performance
![Campaign Marketing](screenshots/campaign_performance.png)

Marketing Insights Summary
![Insights](screenshots/insights.png)

---

# Conclusion

This dashboard provides a comprehensive view of e-commerce revenue performance and marketing campaign effectiveness.

By combining high-level KPIs with deeper campaign analysis, the dashboard helps stakeholders identify key revenue drivers, evaluate marketing strategies, and make data-driven decisions to improve business performance.

---
