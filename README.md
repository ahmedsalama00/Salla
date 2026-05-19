# 📊 Salla Call Center Data Analysis Dashboard

> **Turning call center data into actionable insights — powered by Excel, Power Query, and Power BI.**

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Microsoft%20Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)

---

## 🏢 About the Project

This project is a fully interactive **Power BI Dashboard** built to analyze and monitor the performance of **Salla's Call Center** — one of Saudi Arabia's leading e-commerce platforms. The goal was to transform raw call center data into clear, actionable insights that help managers track agent performance, identify bottlenecks, and improve customer experience.

The dashboard covers **two main report pages** with a professional landing page, built entirely using **Excel**, **Power Query**, and **Power BI (DAX)**.

---

## 🎯 Business Problem

Call center managers were dealing with large volumes of raw data across multiple agents and projects, with no clear way to:
- Monitor key performance indicators (KPIs) in real time
- Identify which agents or projects had the highest abandonment rates
- Spot monthly trends in speed of answer and service levels
- Compare agent performance side by side efficiently

This dashboard was built to solve all of the above.

---

## 📁 Project Structure

```
Salla-CallCenter-Dashboard/
│
├── 📄 Salla_CallCenter.pbix        # Main Power BI file
├── 📊 Salla_CallCenter_Data.xlsx   # Source data (Excel)
└── 📷 screenshots/                 # Dashboard preview images
```

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| **Microsoft Excel** | Data source & initial cleaning |
| **Power Query** | Data transformation & shaping |
| **DAX** | KPI measures & calculations |
| **Power BI Desktop** | Dashboard design & visualization |

---

## 🔄 Data Pipeline

```
Excel (Raw Data)
      │
      ▼
Power Query (Clean & Transform)
      │
      ▼
Data Model (Relationships & Schema)
      │
      ▼
DAX Measures (KPI Calculations)
      │
      ▼
Power BI Visuals (Interactive Dashboard)
```

---

## 📐 Data Model

The data model is built around a single fact table:

**`Salla Call Center Data Base`** — containing:

| Column | Description |
|---|---|
| Agent Name | Name of the call center agent |
| Project | Project assigned to the agent (A, B, C) |
| Date | Date of the calls |
| Month Name | Month extracted for time-based analysis |
| Calls Offered | Total calls received |
| Calls Handled | Total calls successfully handled |
| Calls Handled Within Threshold | Calls answered within the service level threshold |
| Abandonment Count | Number of abandoned calls |
| ASA (Average Speed of Answer) | Average time in seconds to answer a call |

> A Power BI auto-generated Date Table is used for time intelligence support.

---

## 📊 DAX Measures

All KPI measures were built from scratch using DAX:

```dax
-- Total Calls
Total Calls = SUM('Salla Call Center Data Base'[Calls Offered])

-- Average Speed of Answer
AVG of ASA = AVERAGE('Salla Call Center Data Base'[ASA])

-- Handling Rate
Handling Rate = 
DIVIDE(
    SUM('Salla Call Center Data Base'[Calls Handled]),
    SUM('Salla Call Center Data Base'[Calls Offered])
)

-- Service Level
Service Level = 
DIVIDE(
    SUM('Salla Call Center Data Base'[Calls Handled Within Threshold]),
    SUM('Salla Call Center Data Base'[Calls Offered])
)

-- Abandonment Rate
Abandonment Rate = 
DIVIDE(
    SUM('Salla Call Center Data Base'[Abandonment Count]),
    SUM('Salla Call Center Data Base'[Calls Offered])
)

-- Efficiency
Efficiency = 
DIVIDE(
    SUM('Salla Call Center Data Base'[Calls Handled Within Threshold]),
    SUM('Salla Call Center Data Base'[Calls Offered])
) *
DIVIDE(
    SUM('Salla Call Center Data Base'[Calls Handled]),
    SUM('Salla Call Center Data Base'[Calls Offered])
)
```

---

## 📄 Dashboard Pages

### 🏠 Home Page
A professional landing page designed with Salla's brand colors (dark teal & white), featuring:
- Salla logo
- Project title & description
- Navigation buttons to **Overview** and **Agent Performance** pages

---

### 📊 Overview Page
A high-level performance summary with the following components:

**KPI Cards (Top Row):**
| KPI | Value |
|---|---|
| Handling Rate | 98.68% |
| Service Level | 91.06% |
| Abandonment Rate | 1.32% |
| AVG Speed of Answer | 9.22 seconds |

**Visuals:**
- 📈 **AVG of ASA by Month** — Bar chart showing monthly trend of Average Speed of Answer. March peaked at 14.4s, signaling potential staffing issues.
- 📊 **AVG of ASA by Agent** — Horizontal bar chart ranking agents from highest to lowest ASA. Dina (18.0s) and Youssef (17.4s) had the highest ASA.
- 🍩 **Efficiency by Project** — Donut chart showing near-equal efficiency across Project A (34.46%), B (33.1%), and C (32.44%).
- 🍩 **Efficiency by Month** — Donut chart breaking down efficiency distribution across February, March, and April.

**Slicers:**
- Agent Name
- Month Name
- Project

---

### 👥 Agent Performance Page
A deep-dive page focused on individual agent performance:

**Visuals:**
- 🌳 **Decomposition Tree — Abandonment Rate** — Drills down from overall Abandonment Rate (1.32%) → by Project → by Month → by Agent. This allows managers to pinpoint exactly where and when abandonment spikes occur.
  - Highest abandonment by agent: Youssef (7.60%), Huda (7.08%), Rania (4.82%)
  - Highest abandonment by project: Project B (1.66%)
  - Highest abandonment by month: March (2.58%)

- 📊 **Calls Offered VS Calls Handled by Agent** — Side-by-side horizontal bar chart comparing total calls received vs. handled per agent, making it easy to spot agents with the biggest handling gaps.
  - Top agents by volume: Dina (176.4K offered / 171.8K handled), Tariq (159.1K / 157.4K)

**Slicers:**
- Agent Name
- Month Name
- Project

---

## 💡 Key Insights

- ✅ **Overall Handling Rate is excellent at 98.68%** — the team handles nearly all incoming calls.
- ⚠️ **March had the highest ASA (14.4s)** — almost 2.5x higher than February (5.8s), indicating a possible staffing gap or high call volume that month.
- 📌 **Youssef and Huda have the highest abandonment rates** (7.60% and 7.08%) — worth investigating for coaching opportunities.
- 📊 **Efficiency is evenly distributed across all 3 projects** (~33% each) — no single project is significantly underperforming.
- 👑 **Dina handles the highest call volume** (176.4K) with a strong handling rate, making her a top performer.

---

## 🎨 Design Decisions

- **Dark teal color scheme** chosen to align with Salla's brand identity
- **Navigation buttons** on the Home Page for a seamless user experience
- **Decomposition Tree** selected for the Agent Performance page because it allows dynamic, interactive root cause analysis — far more useful than a static table
- **Donut charts** used for efficiency breakdowns to quickly show proportional distribution

---

## 🚀 How to Use

1. Download the `.pbix` file
2. Open with **Power BI Desktop** (free download from Microsoft)
3. If prompted, reconnect the Excel data source from the `/data` folder
4. Use the **slicers** on each page to filter by Agent, Month, or Project
5. Click the **navigation buttons** on the Home Page to move between pages

---

## 📬 Contact

**Ahmed Salama**
*Data Scientist*
- 💼 [LinkedIn Profile](https://www.linkedin.com/in/ahmedsalamaa00/)
- 🐙 [GitHub Profile](https://github.com/ahmedsalama00) 
- 👤 [Portfolio](https://ahmedsalama00.github.io/Ahmed)

---

*If you found this project useful, feel free to ⭐ star the repository!*
