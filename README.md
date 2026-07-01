# 📈 Digital Marketing Campaign Performance Dashboard

### A Power BI Marketing Analytics Project

**By Yusuf Shotunde**

---

## 📌 Table of Contents

1. [Introduction](#-introduction)
2. [Dataset Description](#-dataset-description)
3. [Data Cleaning & Preparation](#-data-cleaning--preparation)
4. [DAX Measures](#-dax-measures)
5. [Dashboard KPIs](#-dashboard-kpis)
6. [Visualizations Created](#-visualizations-created)
7. [Dashboard Interactivity](#-dashboard-interactivity)
8. [Dashboard Design Principles](#-dashboard-design-principles)
9. [Key Insights](#-key-insights)
10. [Analytical Notes & Caveats](#-analytical-notes--caveats)
11. [Recommendations](#-recommendations)
12. [Tools & Tech Stack](#-tools--tech-stack)
13. [How to Use This Repo](#-how-to-use-this-repo)
14. [Author](#-author)
15. [Disclaimer](#-disclaimer)

---

## 🎯 Introduction

This project delivers an interactive **Digital Marketing Campaign Performance Dashboard** built in Power BI, designed to monitor and analyze the performance of digital marketing channels — Email Campaigns, Instagram Ads, Google Ads, Referral, and Influencer Marketing — across an active campaign period from **November 12, 2024 to February 9, 2025**.

The dashboard allows management to:
- Track marketing spend and performance
- Identify high-performing campaigns
- Compare marketing channels
- Evaluate product performance
- Optimize future marketing strategies

---

## 🗂️ Dataset Description

The dataset was provided in Excel and imported into Power BI Desktop, containing the following fields:

| Column | Description |
|---|---|
| Campaign ID | Unique campaign identifier |
| Product Name | Product being promoted |
| Category | Product category |
| Ad Spend (INR) | Amount spent on advertising |
| Impressions | Number of times the ad was shown |
| Clicks | Number of clicks received |
| Conversions | Number of purchases/actions |
| Revenue (INR) | Revenue generated |
| ROI | Return on Investment (per-campaign, as recorded in the source data) |
| Campaign Date | Date of campaign |
| Marketing Channel | Channel used for the campaign |

---

## 🧹 Data Cleaning & Preparation

The following data preparation steps were performed prior to analysis:

1. Loaded the Excel file into Power BI
2. Verified data types:
   - **Campaign Date** converted to Date format
   - **Numeric fields** (Ad Spend, Impressions, Clicks, Conversions, Revenue) stored as Whole Numbers or Decimal Numbers
3. Checked for missing values and duplicates
4. Confirmed categorical fields (Product Name, Category, Marketing Channel) were treated as Text fields

---

## 🧮 DAX Measures

Several calculated measures were built using DAX to support campaign analysis:

| Measure | Formula | Purpose |
|---|---|---|
| **Total Ad Spend** | `SUM('Dataset'[Ad Spend (INR)])` | Aggregate advertising investment |
| **Total Impressions** | `SUM('Dataset'[Impressions])` | Aggregate ad exposure |
| **Total Clicks** | `SUM('Dataset'[Clicks])` | Aggregate click volume |
| **Total Conversions** | `SUM('Dataset'[Conversions])` | Aggregate purchases/actions |
| **Total Revenue** | `SUM('Dataset'[Revenue (INR)])` | Aggregate revenue generated |
| **Click-Through Rate (CTR)** | `DIVIDE([Total Clicks], [Total Impressions])` | Share of impressions that convert to a click |
| **Conversion Rate** | `DIVIDE([Total Conversions], [Total Clicks])` | Share of clicks that convert to a purchase/action |
| **Overall ROI** | `DIVIDE([Total Revenue] - [Total Ad Spend], [Total Ad Spend])` | Blended return on ad spend, cross-validated against the dataset's native ROI column |

---

## 📊 Dashboard KPIs

<img width="1422" height="806" alt="Digital Marketing Campaign Performance Dashboard" src="https://github.com/user-attachments/assets/d5e23caf-cb32-4c49-b85e-36a2c3a66b3e" />

Dahboard & Comprehensive Report Link: https://drive.google.com/drive/folders/1Kq-fJy7uAqBj5GL-SbOBtA0Bwgz2TutK?usp=sharing

Eight KPI cards summarize overall marketing performance at the top of the dashboard:

| KPI | Value |
|---|---|
| Total Ad Spend | ₦2.42M |
| # Impressions | 242M |
| Total Clicks | 12M |
| # Conversions | 1M |
| Total Revenue | ₦344M |
| CTR | 5.09% |
| Conversion % | 9.81% |
| Overall ROI | 141.51 |

**At a glance:** every ₦1 of ad spend returned approximately **₦142 in blended ROI multiple**, on a base of 242M impressions converting through a 5.09% click-through rate and a 9.81% conversion rate, across the Nov 12, 2024 – Feb 9, 2025 campaign window.

---

## 📉 Visualizations Created

### A. Ad Spend by Marketing Channel
**Type:** Bar Chart · **Purpose:** Shows which marketing channel receives the highest advertising investment.

| Channel | Ad Spend |
|---|---|
| Google Ads | ₦0.53M |
| Referral | ₦0.52M |
| Email Campaign | ₦0.46M |
| Instagram Ads | ₦0.46M |
| Influencer Marketing | ₦0.45M |

Spend is fairly evenly distributed across all five channels — the gap between the highest (Google Ads) and lowest (Influencer Marketing) spender is only ₦0.08M, roughly 15%.

### B. Clicks vs Impressions
**Type:** Scatter Chart · **Purpose:** Shows campaign effectiveness in converting impressions into clicks, broken out by Marketing Channel (Email Campaign, Google Ads, Influencer Marketing, and others via legend paging).

### C. Conversion Rate by Category
**Type:** Column/Donut Chart · **Purpose:** Identifies product categories with the highest conversion performance.

The dashboard's donut visual displays five values that sum to exactly 100% — **23.02%, 20.41%, 20.26%, 18.17%, and 18.14%** — across the categories Household, Groceries, Beverages, Personal Care, and Snacks. See [Analytical Notes & Caveats](#-analytical-notes--caveats) for an important clarification on how to interpret this chart alongside the report's separately stated conversion rate figures.

### D. Revenue by Product
**Type:** Bar/Area Chart · **Purpose:** Identifies which products generate the highest revenue from marketing campaigns.

The chart spans a wide product range (Cold Drink, Biscuits, Dishwash, Air Freshener, Cooking [oil], Garbage [bags], Rice, Floor Cleaner, Soap, Shampoo, Eggs, Moisturizer, Protein Bar, Juice, Nuts), with revenue **declining steadily from a peak of ~₦19M for the top product down to ~₦12M** for the lowest-revenue product shown — indicating a broad, long-tail product portfolio rather than one dominant SKU.

### E. ROI by Product / Category
**Type:** Column Chart · **Purpose:** Helps identify the most profitable campaigns at the category level.

| Category | ROI |
|---|---|
| Household | 93.73K |
| Personal Care | 87.44K |
| Groceries | 61.63K |
| Snacks | 61.01K |
| Beverages | 56.11K |

### F. Time Trend Analysis
**Type:** Line Chart · **Purpose:** Tracks marketing performance over time across four measures plotted together: Sum of Conversions, Sum of Clicks, Sum of Ad Spend (INR), and Sum of ROI, from November 2024 through February 2025.

### Conversions by Channel (side panel)
| Channel | Conversions |
|---|---|
| Referral | 250,007 |
| Instagram Ads | 248,712 |
| Google Ads | 246,967 |
| Influencer Marketing | 236,723 |
| Email Campaign | 227,709 |

---

## 🎛️ Dashboard Interactivity

The following slicers were added to allow dynamic filtering:

| Slicer | Purpose |
|---|---|
| Campaign Date | Filter by campaign period (date-range slider) |
| Product Name | Analyze individual products |
| Category | Analyze product categories |
| Marketing Channel | Compare performance across channels |

These slicers allow users to interact with the dashboard and view specific campaign segments in combination — for example, filtering to Household-category products promoted via Referral in December 2024.

---

## 🎨 Dashboard Design Principles

The following design practices were applied throughout the build:
- Clean layout with logical grouping of visuals
- KPIs placed at the top for quick insight
- Consistent color scheme
- Adequate spacing between visuals
- Clear dashboard title and section labels

---

## 💡 Key Insights

### A. Which marketing channel generates the most revenue?
**Top Channel: Google Ads**
- Google Ads: ₦74.08M
- Referral: ₦73.30M
- Instagram Ads: ₦71.94M

**Insight:** Google Ads is the highest revenue-generating channel, although Referral is very close — within 1% of Google Ads' revenue.

### B. Which product has the highest ROI?
**Top Product: Air Freshener**
- ROI ≈ 258.6 (very high)
- Eggs: 240.9
- Biscuits: 194.1

**Insight:** Air Freshener delivers the highest return per marketing spend.
**Recommendation:** Focus more marketing budget on high-ROI consumables.

### C. Which campaigns generate the most conversions?
**Top Channel: Referral Marketing**
- Referral: 250,007 conversions
- Instagram Ads: 248,712
- Google Ads: 246,967

**Insight:** Referral campaigns generate the most conversions, indicating strong trust-based marketing and word-of-mouth effectiveness.
**Recommendation:** Increase investment in referral programs and influencer partnerships.

### D. How does marketing performance change over time?
**Insight:** Campaign performance fluctuates across the Nov 2024 – Feb 2025 window, with peaks suggesting seasonal demand and campaign bursts. ROI and conversions tend to move together.

**Key Observation:** When Ad Spend increases, Conversions and Revenue also increase — however, ROI varies, meaning efficiency changes over time rather than scaling linearly with spend.

**Recommendation:** Identify peak-performing periods and replicate successful campaign timing.

### E. Which category has the best conversion rate?
**Top Category: Household**
- Household: 11.25% conversion rate
- Groceries: 9.98%
- Beverages: 9.91%

**Insight:** Household products convert the best — customers are more likely to purchase essential, frequently used goods.
**Recommendation:** Prioritize Household category campaigns and bundle household products for promotions.

---

## 🔍 Analytical Notes & Caveats

In the interest of a fully robust report, two measurement-design nuances in the dashboard are worth flagging explicitly — not as errors, but as interpretation notes for anyone extending this analysis:

### 1. Two different "conversion rate by category" figures appear in this project
The dashboard's donut visual, titled *"Conversion Rate by Category,"* shows five values that sum to exactly 100% (23.02%, 20.41%, 20.26%, 18.17%, 18.14%). A metric that sums to 100% across categories is mathematically a **share of total conversions**, not a true conversion rate (which is typically `Conversions ÷ Clicks` and would not be expected to sum to 100% across unrelated categories). The report separately states genuine conversion-rate figures per category — Household 11.25%, Groceries 9.98%, Beverages 9.91% — which are single-digit-to-low-teens percentages, consistent with a true clicks-to-conversions ratio. **When citing "conversion rate by category," use the 11.25% / 9.98% / 9.91% figures**; the donut chart is better read as "share of total conversions contributed by each category."

### 2. "ROI by Product/Category" appears to use a different aggregation than "Overall ROI"
The E. visual shows category-level ROI in the tens of thousands (e.g., Household 93.73K), while the report's individual product ROI figures are unitless ratios in the low hundreds (e.g., Air Freshener ≈ 258.6). This is consistent with the chart summing each campaign row's individual ROI value across many records — a valid way to rank relative profitability *within this chart*, but not directly comparable to the blended `Overall ROI` DAX measure (`(Total Revenue − Total Ad Spend) ÷ Total Ad Spend` = 141.51), which is computed at the aggregate level rather than summed row-by-row. Both are legitimate views, but they answer different questions: the E. visual ranks categories by *total accumulated ROI across all their campaigns* (favoring categories with more campaign rows), while the Overall ROI KPI reflects the *single blended return* across the whole ₦2.42M spend.

### 3. The Time Trend chart plots four measures of very different magnitude on one shared axis
Sum of Conversions (millions), Sum of Clicks (hundreds of thousands), Sum of Ad Spend (INR, in the low millions), and Sum of ROI (a ratio around 141) are plotted together on a single Y-axis. Because ROI's natural scale (~100s) is dwarfed by Conversions' scale (~millions), the ROI line will visually flatten near zero regardless of its real fluctuation. **A secondary axis (or normalized/indexed values) would make the ROI trend line meaningfully readable** alongside the volume-based measures.

None of these notes suggest the dashboard's headline KPIs are wrong — the top-level Total Ad Spend, Revenue, CTR, Conversion %, and Overall ROI figures are all straightforward `SUM`/`DIVIDE` measures and are reliable as reported. The notes above apply specifically to the two multi-category comparison charts and the combined trend line.

---

## 🧭 Recommendations

1. **Reallocate incremental budget toward Referral and Influencer channels**, which drive the most conversions (250,007 and strong secondary volume) at trust-based, lower-friction acquisition cost.
2. **Double down on high-ROI consumables** — Air Freshener, Eggs, and Biscuits — as flagship products in future campaign creative and budget weighting.
3. **Prioritize and bundle Household category products**, which convert at nearly double the rate of some other categories (11.25% vs. 9.91%–9.98%).
4. **Investigate seasonal peak periods** identified in the Time Trend Analysis (after adding a secondary axis per the caveat above) to replicate successful campaign timing in future planning cycles.
5. **Standardize ROI reporting** across the dashboard — clarify in the UI whether each ROI visual represents a summed, weighted, or blended calculation, to prevent stakeholders from directly comparing figures that use different underlying logic (see Analytical Notes above).
6. **Relabel the "Conversion Rate by Category" donut** as "Share of Conversions by Category," and consider adding a companion visual showing true category-level conversion rate (Conversions ÷ Clicks) to avoid ambiguity for dashboard viewers.

---

## 🛠️ Tools & Tech Stack

| Tool | Purpose |
|---|---|
| **Microsoft Excel** | Original data source format |
| **Microsoft Power BI Desktop** | Data import, modeling, DAX measures, and dashboard build |
| **DAX** | Total Ad Spend, Total Impressions, Total Clicks, Total Conversions, Total Revenue, CTR, Conversion Rate, and Overall ROI measures |
| **Power BI Slicers** | Interactive filtering across Campaign Date, Product Name, Category, and Marketing Channel |

---

## 📂 How to Use This Repo

```
├── data/
│   └── marketing_campaign_dataset.xlsx
├── dashboard/
│   └── digital_marketing_campaign_dashboard.pbix
├── report/
│   └── Yusuf_Shotunde-_Digital_Marketing_Campaign_Performance_Dashboard_Report.pdf
└── README.md
```

1. Clone or download this repository
2. Open `digital_marketing_campaign_dashboard.pbix` in **Power BI Desktop** to explore the live dashboard
3. Use the **Campaign Date / Product Name / Category / Marketing Channel** slicers to filter all visuals interactively
4. Review the accompanying PDF report for the full narrative write-up

---

## 👤 Author

*(Yusuf Shotunde, LinkedIn: www.linkedin.com/in/yusuf-shotunde / GitHub:  https://github.com/Yusinho / CV: https://github.com/Yusinho/my-portfolio/blob/main/Yusuf_Lanre_Shotunde_CV.pdf )*

---

## 📄 Disclaimer

This project was built for **portfolio and educational demonstration purposes**. All figures in this report are drawn directly from the dashboard visuals and the accompanying PDF report. The measurement-design notes in this README (see [Analytical Notes & Caveats](#-analytical-notes--caveats)) reflect an independent review of the numbers as presented and are intended to strengthen, not undermine, the credibility of this work — they should be verified against the underlying `.pbix` data model before being cited externally.


