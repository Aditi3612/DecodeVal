# Decoding Customer Value — A SQL-Driven Retention Strategy

[![MySQL](https://img.shields.io/badge/MySQL-8.0-blue.svg?style=flat-square&logo=mysql)](https://www.mysql.com/)
[![Power BI](https://img.shields.io/badge/Power_BI-DAX_Dashboard-F2C811.svg?style=flat-square&logo=powerbi)](https://powerbi.microsoft.com/)
[![Python](https://img.shields.io/badge/Python-EDA_%26_Validation-3776AB.svg?style=flat-square&logo=python)](https://www.python.org/)
[![Status](https://img.shields.io/badge/Status-Complete_%26_Verified-success.svg?style=flat-square)]()

> **Executive Overview:** Advanced SQL feature engineering, RFM segmentation, and customer lifetime value (LTV) diagnostic over **3,900 e-commerce customer profiles**. Evaluates promotional dependency, spend concentration, and retention drivers for a direct-to-consumer fashion platform.

---

## Quick Stats & Strategic Findings

| Metric / Dimension | Value / Finding | Strategic Implication |
| :--- | :--- | :--- |
| **Analyzed Cohort** | **3,900 Customer Profiles** | Full customer transaction history audited in MySQL. |
| **Spend Concentration** | ** [ to ,100] (~100x range)** | Top 10% (VIP decile) accounts for disproportionate historical revenue. |
| **Promo Dependency** | **Coupon-Independent Retention** | High-LTV repeat buyers purchase regardless of discount codes. |
| **Data Integrity Fix** | **SQL LAG Gap-Detection ETL** | Identified and fixed silent batch row-drop import anomalies. |
| **Segmentation Model** | **4 Customer Value Tiers** | Isolated high-churn risk accounts from sticky repeat cohorts. |

---

## Core Deliverables & Reports

| Deliverable | Format | Focus Area |
| :--- | :--- | :--- |
| **[Customer Intelligence Report](submission%20pdf/Customer_Intelligence_Report.pdf)** | PDF / HTML | Strategic playbook, promotional restructuring, and VIP retention pilot. |
| **[SQL Segmentation & Code Answers](submission%20pdf/SQL_Segmentation___Code_and_Answers.pdf)** | PDF / HTML | Production MySQL queries, window functions, and statistical hypothesis tests. |
| **[Feature Engineering Spec](submission%20pdf/Feature_Engineering.pdf)** | PDF / HTML | Mathematical derivations for synthetic loyalty, frequency, and value constructs. |
| **[Segmentation Dashboard](Decoding%20Customer%20Value%20—%20Segmentation%20Dashboard.pbix)** | .pbix | 4-Panel Power BI dashboard with DAX measures and cohort breakdowns. |

---

## The 4-Panel Analytical Framework (Power BI)

1. **Spend & Value Distribution (Panel 1):** Uncovered ~100x revenue variance between bottom and top deciles ( [ to ,100]), isolating the top 390 VIP accounts.
2. **Loyalty x Promo Dependency (Panel 2):** Proved repeat buying is organic and promo-independent, demonstrating that continuous coupon blasts drain margins without driving LTV.
3. **Geographic Mix (Panel 3):** Evaluated state-level purchasing power and channel preferences.
4. **Category Affinities & Churn (Panel 4):** Modelled repeat purchase rates across product categories and isolated 4 distinct churn-risk tiers.

---

## Technical Architecture & Data Engineering

- **MySQL 8.0:** Advanced CTEs, NTILE decile splits, LAG / LEAD window analytics, aggregate profiling.
- **Data Pipeline & ETL:** Custom SQL gap-detection queries resolving silent row-drop import anomalies.
- **Microsoft Power BI:** DAX cohort retention measures, dynamic LTV curves, multi-dimensional filtering.

---

## Business Strategy & Recommendations

1. **VIP Retention Pilot:** Roll out an exclusive cashback/tier program for the top 390 VIP customers, tested against a 10% held-out control group.
2. **Promotional Margin Reallocation:** Reallocate discount budget away from blanket coupon blasts toward product assortment and delivery SLA enhancements.
3. **Event-Level Telemetry:** Implement purchase timestamp logging to track D7/D30/D90 repurchase velocity.
