<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,12,24&height=200&section=header&text=PhonePe%20Payment%20Insights&fontSize=44&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Payment%20insights%2C%20powering%20Bharat&descSize=18&descAlignY=58" alt="PhonePe Payment Insights Dashboard banner" width="100%"/>

<br/>

<img src="https://img.shields.io/badge/PhonePe-5F259F?style=for-the-badge&logo=phonepe&logoColor=white" alt="PhonePe"/>
<img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI"/>
<img src="https://img.shields.io/badge/DAX-8E44AD?style=for-the-badge&logo=microsoft&logoColor=white" alt="DAX"/>
<img src="https://img.shields.io/badge/Power%20Query-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" alt="Power Query"/>
<img src="https://img.shields.io/badge/UPI-Digital%20Payments-00B386?style=for-the-badge&logo=googlepay&logoColor=white" alt="UPI"/>

<br/>

<img src="https://img.shields.io/badge/Status-Completed-success?style=flat-square" alt="Status"/>
<img src="https://img.shields.io/badge/Theme-Light%20%26%20Dark-5F259F?style=flat-square" alt="Theme"/>
<img src="https://img.shields.io/badge/Records-~300K-blue?style=flat-square" alt="Records"/>
<img src="https://img.shields.io/badge/Made%20with-❤-red?style=flat-square" alt="Made with love"/>

<h3>An interactive Power BI dashboard that analyses PhonePe digital payment transactions<br/>across time, services, user age groups and usage patterns.</h3>

<a href="#-dashboard-preview"><b>📸 Preview</b></a> &nbsp;•&nbsp;
<a href="#-key-metrics"><b>📊 KPIs</b></a> &nbsp;•&nbsp;
<a href="#-key-insights"><b>💡 Insights</b></a> &nbsp;•&nbsp;
<a href="#-data-preparation-and-modelling"><b>🛠 Modelling</b></a> &nbsp;•&nbsp;
<a href="#-getting-started"><b>🚀 Get Started</b></a>

</div>

---

## 📸 Dashboard Preview

<div align="center">

<img width="826" height="457" alt="PhonePe dashboard overview" src="https://github.com/user-attachments/assets/8ee2ecf2-b60e-4232-b996-737e3b1ae95e" />

<br/><br/>

<table>
  <tr>
    <td align="center"><img width="460" alt="Dashboard view 2" src="https://github.com/user-attachments/assets/78da8540-6d92-45bb-8ffb-52b2c0ccf213" /><br/><sub><b>Dashboard view 2</b></sub></td>
    <td align="center"><img width="460" alt="Dashboard view 3" src="https://github.com/user-attachments/assets/7e3fb8a7-d2f9-4121-9a38-938288e4a74c" /><br/><sub><b>Dashboard view 3</b></sub></td>
  </tr>
</table>

</div>

> 🎨 The dashboard ships in both **Light** and **Dark** themes, styled with a PhonePe-inspired purple palette.

---

## 📑 Table of Contents

<details>
<summary><b>Click to expand</b></summary>

- [🌟 Project Overview](#-project-overview)
- [🎯 Objectives](#-objectives)
- [📊 Key Metrics](#-key-metrics)
- [🧩 Dashboard Features](#-dashboard-features)
- [💡 Key Insights](#-key-insights)
- [🗂 Dataset](#-dataset)
- [🧰 Tools and Technologies](#-tools-and-technologies)
- [📁 Project Structure](#-project-structure)
- [🛠 Data Preparation and Modelling](#-data-preparation-and-modelling)
- [🎨 Design Approach](#-design-approach)
- [🚀 Getting Started](#-getting-started)
- [🔮 Future Improvements](#-future-improvements)
- [👤 Author](#-author)

</details>

---

## 🌟 Project Overview

UPI payments are central to how India transacts. This project turns raw PhonePe transaction data into a clear, interactive dashboard that answers questions such as:

| ❓ Question | ✅ Answered by |
|---|---|
| How many transactions happen, and how much money moves through the platform? | KPI cards |
| Is the business growing month over month? | MoM growth + trend chart |
| Which services and age groups drive the most activity? | Service bar chart + age donut |
| Who are the highest-value users, and when do people transact most? | Top 5 users + weekday/weekend split |

Built in **Power BI** with a custom purple theme, available in **light** and **dark** versions.

---

## 🎯 Objectives

- ✅ Track overall transaction volume, value, unique users and success rate
- 📈 Measure month-over-month (MoM) growth
- 🧾 Compare services by transaction count and transaction value
- 👥 Understand user demographics through age-segment contribution
- 🏆 Identify top users by transaction value
- 📅 Compare weekday and weekend usage
- 🎛 Filter everything by **Month** and **Payment Status** (Failed / Pending / Successful)

---

## 📊 Key Metrics

<div align="center">

<table>
  <tr>
    <td align="center" width="25%">
      <h1>300K</h1>
      <b>🔁 Total Transactions</b><br/>
      <img src="https://img.shields.io/badge/MoM-▲%208.97%25-success?style=flat-square" alt="MoM growth"/>
    </td>
    <td align="center" width="25%">
      <h1>3.47bn</h1>
      <b>💰 Total Value</b><br/>
      <img src="https://img.shields.io/badge/MoM-▲%208.98%25-success?style=flat-square" alt="MoM growth"/>
    </td>
    <td align="center" width="25%">
      <h1>108K</h1>
      <b>👤 Unique Users</b><br/>
      <img src="https://img.shields.io/badge/Trend-Sparkline-5F259F?style=flat-square" alt="Trend"/>
    </td>
    <td align="center" width="25%">
      <h1>96.00%</h1>
      <b>✅ Success Rate</b><br/>
      <img src="https://img.shields.io/badge/Successful%20÷%20Total-blue?style=flat-square" alt="Formula"/>
    </td>
  </tr>
</table>

</div>

---

## 🧩 Dashboard Features

| Visual | What it shows |
|---|---|
| 🧮 **KPI Cards** | Total transactions, total value, unique users and success rate, with MoM growth and mini trend lines |
| 📈 **Transactions Over Time** | Monthly (Jan to Dec) trend of count and value on a dual-axis area chart |
| 🍩 **Age Segment Contribution** | Donut chart of Gen X, Millennials, Gen Z and Boomers |
| 📊 **Service Transaction Value Analysis** | Value by category: Loans, Insurance, Money Transfer, Recharge Bills |
| 🏆 **Top 5 Users (By Value)** | Highest-value users, led by Michael Smith at 1.82M |
| 📅 **Weekday vs Weekend Usage** | Share of transactions on weekdays vs weekends |
| 💡 **Insights Panel** | Auto-highlighted takeaway for quick reading |
| 🎛 **Slicers** | Month dropdown and Payment Status buttons (Failed / Pending / Successful) |

<details>
<summary><b>➕ Additional views (click to expand)</b></summary>

<br/>

**Transactions by Service Type (count)**

| Service | Transactions |
|---|---|
| To UPI ID | ~38K |
| To Self Account | ~38K |
| To Mobile Number | ~37K |
| To QR Code | ~37K |
| Bike Loan | ~13K |

**Transaction Value by Service Type**

| Service | Value |
|---|---|
| Credit Score | 622.24M |
| To Mobile Number | 94.29M |
| FASTag Recharge | 12.82M |
| DTH | 12.64M |
| Cable TV | 12.61M |

</details>

---

## 💡 Key Insights

<table>
  <tr>
    <td width="50%">

**📈 Healthy growth**
Transaction count (+8.97%) and value (+8.98%) both grew about 9% month over month.

    </td>
    <td width="50%">

**🛡 Very reliable platform**
The success rate stands at 96%.

    </td>
  </tr>
  <tr>
    <td>

**🏦 Loans dominate value**
Loans contribute about 2.5bn of the 3.47bn total, far ahead of Insurance (0.5bn), Money Transfer (0.4bn) and Recharge Bills (0.1bn).

    </td>
    <td>

**👥 Age mix**
Gen X (37.4%) and Millennials (37.3%) account for about three quarters of activity. Gen Z adds 20.74% and Boomers 4.56%.

    </td>
  </tr>
  <tr>
    <td>

**📅 Weekday-heavy usage**
About 71.6% of transactions happen on weekdays and 28.4% on weekends.

    </td>
    <td>

**🔄 Peer-to-peer drives volume**
Transfers to UPI ID, self account, mobile number and QR code each see roughly 37K to 38K transactions, well above Bike Loan (~13K).

    </td>
  </tr>
</table>

**⭐ A few power users:** the top 5 users each have between 1.21M and 1.82M in transaction value.

### Visual snapshots

```mermaid
pie showData title Age Segment Contribution (%)
    "Gen X" : 37.4
    "Millennials" : 37.3
    "Gen Z" : 20.74
    "Boomers" : 4.56
```

```mermaid
pie showData title Weekday vs Weekend Transactions (%)
    "Weekdays" : 71.6
    "Weekends" : 28.4
```

---

## 🗂 Dataset

| Property | Details |
|---|---|
| 📦 **Source** | `<add dataset source / Kaggle link / how it was collected>` |
| 🗓 **Period covered** | `<e.g. Jan 2024 to Dec 2024>` |
| 🧾 **Records** | About 300K transactions |
| 🏷 **Main fields** | Transaction ID, user, date/month, service type, amount, payment status, age group `<edit to match your data>` |

> ℹ️ **Note:** User names in the dashboard are sample or synthetic data used for demonstration.

---

## 🧰 Tools and Technologies

<div align="center">

<img src="https://img.shields.io/badge/Power%20BI%20Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI Desktop"/>
<img src="https://img.shields.io/badge/Power%20Query-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" alt="Power Query"/>
<img src="https://img.shields.io/badge/DAX-8E44AD?style=for-the-badge&logo=microsoft&logoColor=white" alt="DAX"/>
<img src="https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white" alt="Figma"/>
<img src="https://img.shields.io/badge/Canva-00C4CC?style=for-the-badge&logo=canva&logoColor=white" alt="Canva"/>
<img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>

</div>

| Tool | Purpose |
|---|---|
| **Power BI Desktop** | Data modelling, DAX measures and visuals |
| **Power Query** | Cleaning and transforming data |
| **DAX** | KPIs, MoM growth and success rate |
| **Figma / Canva** *(optional)* | Background and layout design `<edit as needed>` |

---

## 📁 Project Structure

```text
PhonePe-Power-BI-Dashboard/
│
├── 📊 PhonePe_Analysis.pbix        # Power BI report file
├── 📂 data/
│   └── phonepe_data.csv            # Dataset (or link to the source)
├── 🖼 images/
│   ├── dashboard-light.png         # Light theme screenshot
│   ├── dashboard-dark.png          # Dark theme screenshot
│   ├── dashboard-template.png      # Blank background layout
│   ├── service-type-count.png      # Transactions by service type
│   └── service-type-value.png      # Value by service type
└── 📝 README.md
```

---

## 🛠 Data Preparation and Modelling

```mermaid
flowchart LR
    A[📥 Import<br/>Raw CSV] --> B[🧹 Clean<br/>Power Query]
    B --> C[📅 Date Table]
    C --> D[🧬 Derived Columns<br/>Month · Weekday/Weekend · Age Segment]
    D --> E[🧮 DAX Measures]
    E --> F[📊 Visuals + Slicers]
    F --> G[🎨 Light & Dark Themes]

    style A fill:#5F259F,color:#fff,stroke:#3d1670
    style B fill:#7B3FBF,color:#fff,stroke:#3d1670
    style C fill:#8E5BD0,color:#fff,stroke:#3d1670
    style D fill:#A276DB,color:#fff,stroke:#3d1670
    style E fill:#F2C811,color:#000,stroke:#b8960a
    style F fill:#00B386,color:#fff,stroke:#007a5c
    style G fill:#2D2A3E,color:#fff,stroke:#000
```

<details open>
<summary><b>Step-by-step</b></summary>

<br/>

1. **Import** the dataset into Power BI.
2. **Clean** the data in Power Query: fix data types, handle nulls and remove duplicates.
3. **Create a Date table** to enable month-wise analysis and MoM growth.
4. **Derive columns:** Month, Weekday/Weekend flag and Age Segment.
5. **Write DAX measures** (see below).
6. **Build visuals** and connect the Month and Payment Status slicers across the report.

</details>

<details>
<summary><b>🧮 DAX measures (click to expand)</b></summary>

<br/>

| Measure | Definition |
|---|---|
| Total Transactions | Count of all transactions |
| Total Value | Sum of transaction amount |
| Unique Users | Distinct count of users |
| Successful Rate | `Successful transactions ÷ Total transactions` |
| MoM Growth % | Change vs previous month, for both transactions and value |

```DAX
-- Example (adjust table and column names to match your model)
Successful Rate =
DIVIDE (
    CALCULATE ( COUNTROWS ( Transactions ), Transactions[Status] = "Successful" ),
    COUNTROWS ( Transactions )
)

Transactions MoM % =
VAR CurrentMonth = [Total Transactions]
VAR PreviousMonth =
    CALCULATE ( [Total Transactions], DATEADD ( 'Date'[Date], -1, MONTH ) )
RETURN
    DIVIDE ( CurrentMonth - PreviousMonth, PreviousMonth )
```

</details>

---

## 🎨 Design Approach

<div align="center">

| 🟣 | 🧱 | 🌗 | 📉 | 💬 |
|:---:|:---:|:---:|:---:|:---:|
| **PhonePe-inspired purple palette** | **Rounded cards** on a custom background | **Light & dark** versions | **KPI sparklines** for instant trend context | **Insights panel** with the takeaway up front |

</div>

<table>
  <tr>
    <td align="center"><img src="https://img.shields.io/badge/-%235F259F-5F259F?style=for-the-badge" alt="Primary purple"/><br/><sub>Primary<br/><code>#5F259F</code></sub></td>
    <td align="center"><img src="https://img.shields.io/badge/-%23A276DB-A276DB?style=for-the-badge" alt="Light purple"/><br/><sub>Accent<br/><code>#A276DB</code></sub></td>
    <td align="center"><img src="https://img.shields.io/badge/-%2300B386-00B386?style=for-the-badge" alt="Green"/><br/><sub>Success<br/><code>#00B386</code></sub></td>
    <td align="center"><img src="https://img.shields.io/badge/-%23F2C811-F2C811?style=for-the-badge" alt="Yellow"/><br/><sub>Highlight<br/><code>#F2C811</code></sub></td>
    <td align="center"><img src="https://img.shields.io/badge/-%232D2A3E-2D2A3E?style=for-the-badge" alt="Dark"/><br/><sub>Dark theme<br/><code>#2D2A3E</code></sub></td>
  </tr>
</table>

> 🎨 Palette values above are suggestions. Replace them with the exact hex codes from your Power BI theme file if they differ.

---

## 🚀 Getting Started

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/PhonePe-Power-BI-Dashboard.git

# 2. Open the report
cd PhonePe-Power-BI-Dashboard
# Open PhonePe_Analysis.pbix in Power BI Desktop
```

**Requirements**

- 🪟 Windows with [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)
- 📄 The dataset placed in the `data/` folder, if the `.pbix` file prompts you to refresh the source

**How to use the dashboard**

1. Use the **Month** dropdown to focus on a single month.
2. Click the **Payment Status** buttons (Failed / Pending / Successful) to filter every visual.
3. Click any bar, donut slice or user to cross-highlight the rest of the report.

---

## 🔮 Future Improvements

- [ ] Add state-wise and city-wise geographic analysis with a map visual
- [ ] Add a failure-reason breakdown for failed and pending transactions
- [ ] Add drill-through pages for individual users and services
- [ ] Publish to Power BI Service and embed a live link
- [ ] Add forecasting for transaction value

---

## 👤 Author

<div align="center">

**`<Your Name>`**

<a href="https://github.com/<your-username>"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
<a href="https://www.linkedin.com/in/<your-profile>"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="mailto:<your-email>"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>

<br/><br/>

⭐ **If you found this project useful, please give it a star!** ⭐

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,12,24&height=120&section=footer" alt="footer" width="100%"/>

</div>
