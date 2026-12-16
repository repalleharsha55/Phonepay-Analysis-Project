# PhonePe Payment Insights Dashboard (Power BI)
    <img width="518" height="37" alt="tech-stack" src="https://github.com/user-attachments/assets/06d8731b-be72-4bf8-9542-31e9739feb4d" />

> **Payment insights, powering Bharat.** An interactive Power BI dashboard that analyses PhonePe digital payment transactions across time, services, user age groups and usage patterns.

![Dashboard](   <img width="826" height="457" alt="image" src="https://github.com/user-attachments/assets/8ee2ecf2-b60e-4232-b996-737e3b1ae95e" />
                <img width="714" height="411" alt="Screenshot 2026-12-16 173806" src="https://github.com/user-attachments/assets/78da8540-6d92-45bb-8ffb-52b2c0ccf213" />
                <img width="621" height="383" alt="Screenshot 2026-12-16 173823" src="https://github.com/user-attachments/assets/7e3fb8a7-d2f9-4121-9a38-938288e4a74c" />

  )

---
## Table of Contents
- [Project Overview](#project-overview)
- [Objectives](#objectives)
- [Key Metrics](#key-metrics)
- [Dashboard Features](#dashboard-features)
- [Key Insights](#key-insights)
- [Dataset](#dataset)
- [Tools and Technologies](#tools-and-technologies)
- [Project Structure](#project-structure)
- [Data Preparation and Modelling](#data-preparation-and-modelling)
- [Design Approach](#design-approach)

---

## Project Overview

UPI payments are central to how India transacts. This project turns raw PhonePe transaction data into a clear, interactive dashboard that answers questions such as:

- How many transactions happen, and how much money moves through the platform?
- Is the business growing month over month?
- Which services and age groups drive the most activity?
- Who are the highest-value users, and when do people transact most?

The dashboard was built in **Power BI** with a custom PhonePe-inspired purple theme, and it comes in both **light** and **dark** versions.

## Objectives

- Track overall transaction volume, value, unique users and success rate
- Measure month-over-month (MoM) growth
- Compare services by transaction count and transaction value
- Understand user demographics through age-segment contribution
- Identify top users by transaction value
- Compare weekday and weekend usage
- Let users filter everything by **Month** and **Payment Status** (Failed / Pending / Successful)

## Key Metrics

| KPI | Value | Notes |
|---|---|---|
| Total Transactions | **300K** | 8.97% MoM growth |
| Total Value | **3.47bn** | 8.98% MoM growth |
| Unique Users | **108K** | Trend sparkline included |
| Successful Rate | **96.00%** | Successful / total transactions |

## Dashboard Features

| Visual | What it shows |
|---|---|
| **KPI Cards** | Total transactions, total value, unique users, success rate, with MoM growth and mini trend lines |
| **Transactions Over Time** | Monthly (Jan to Dec) trend of transaction count and transaction value on a dual-axis area chart |
| **Age Segment Contribution** | Donut chart of Gen X, Millennials, Gen Z and Boomers |
| **Service Transaction Value Analysis** | Bar chart of value by service category: Loans, Insurance, Money Transfer, Recharge Bills |
| **Top 5 Users (By Transaction Value)** | Highest-value users, led by Michael Smith at 1.82M |
| **Weekday vs Weekend Usage** | Share of transactions on weekdays vs weekends |
| **Insights Panel** | Auto-highlighted takeaway for quick reading |
| **Slicers** | Month dropdown and Payment Status buttons (Failed / Pending / Successful) |

### Additional Views
- **Transactions by Service Type (count):** To UPI ID (~38K), To Self Account (~38K), To Mobile Number (~37K), To QR Code (~37K), Bike Loan (~13K)
- **Transaction Value by Service Type:** Credit Score (622.24M), To Mobile Number (94.29M), FASTag Recharge (12.82M), DTH (12.64M), Cable TV (12.61M)

## Key Insights

1. **Healthy growth:** Both transaction count (+8.97%) and transaction value (+8.98%) grew by about 9% month over month.
2. **Very reliable platform:** The success rate is 96%.
3. **Loans dominate value:** Loans contribute about 2.5bn of the 3.47bn total, far ahead of Insurance (0.5bn), Money Transfer (0.4bn) and Recharge Bills (0.1bn).
4. **Age mix:** Gen X (37.4%) and Millennials (37.3%) together account for about three quarters of activity. Gen Z contributes 20.74% and Boomers 4.56%.
5. **Weekday-heavy usage:** About 71.6% of transactions happen on weekdays and 28.4% on weekends.
6. **Peer-to-peer transfers drive volume:** Transfers to UPI ID, self account, mobile number and QR code each have roughly 37K to 38K transactions, well above Bike Loan (~13K).
7. **A few power users:** The top 5 users each have between 1.21M and 1.82M in transaction value.

## Dataset

- **Source:** `<add dataset source / Kaggle link / how it was collected>`
- **Period covered:** `<e.g. Jan 2024 to Dec 2024>`
- **Records:** about 300K transactions
- **Main fields:** transaction ID, user, date/month, service type, amount, payment status, age group `<edit to match your data>`

> Note: User names in the dashboard are sample or synthetic data used for demonstration.

## Tools and Technologies

- **Power BI Desktop** for data modelling, DAX measures and visuals
- **Power Query** for cleaning and transforming data
- **DAX** for KPIs, MoM growth and success rate
- **Figma / Canva** (optional) for the background and layout design `<edit as needed>`

## Project Structure

```
PhonePe-Power-BI-Dashboard/
│
├── PhonePe_Analysis.pbix        # Power BI report file
├── data/
│   └── phonepe_data.csv         # Dataset (or link to the source)
├── images/
│   ├── dashboard-light.png      # Light theme screenshot
│   ├── dashboard-dark.png       # Dark theme screenshot
│   ├── dashboard-template.png   # Blank background layout
│   ├── service-type-count.png   # Transactions by service type
│   └── service-type-value.png   # Value by service type
└── README.md
```

## Data Preparation and Modelling

1. **Import** the dataset into Power BI.
2. **Clean** the data in Power Query: fix data types, handle nulls and remove duplicates.
3. **Create a Date table** to enable month-wise analysis and MoM growth.
4. **Derive columns:** Month, Weekday/Weekend flag and Age Segment.
5. **Write DAX measures:**
   - Total Transactions
   - Total Value
   - Unique Users (distinct count)
   - Successful Rate = successful transactions / total transactions
   - MoM Growth % for transactions and value
6. **Build visuals** and connect the Month and Payment Status slicers across the report.

## Design Approach

- A **PhonePe-inspired purple palette** for a consistent brand feel
- Custom background layout with rounded cards for each visual
- **Light and dark theme** versions of the same dashboard
- KPI cards with sparklines for instant trend context
- A short Insights panel so viewers get the takeaway without digging

