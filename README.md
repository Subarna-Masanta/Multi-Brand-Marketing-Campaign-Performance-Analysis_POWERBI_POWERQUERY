# Multi-Brand Marketing Campaign Performance Analysis

## Project Overview

This project analyses marketing campaign performance across three beauty and cosmetics brands — **Nykaa, Purplle, and Tira** — using **Power BI, Power Query, and DAX**.

The objective is to evaluate campaign effectiveness across brands, campaign types, customer segments, target audiences, marketing channels, languages, and time periods. The analysis uses an interactive Power BI dashboard and quantitative comparisons to identify performance patterns and generate data-driven marketing recommendations.

**Analysis period:** 1 July 2024 – 24 June 2025  
**Total records analysed:** 166,665  
**Brands covered:** Nykaa, Purplle, and Tira

---

## Business Problem

Marketing teams need to understand which campaigns, channels, audiences, and languages are associated with stronger campaign outcomes. Without a consolidated view, comparing performance across brands and identifying opportunities to improve marketing efficiency can be difficult.

This project addresses the following questions:

- How do Nykaa, Purplle, and Tira compare in revenue, conversions, engagement, and ROI?
- Which campaign types deliver the highest average revenue and ROI?
- Which customer segments and target audiences contribute the most conversions?
- How do marketing channels perform in terms of average revenue and ROI?
- Which languages are associated with stronger campaign outcomes?
- How does campaign performance change over time?
- What actions could help improve campaign targeting and resource allocation?

---

## Dataset Overview

The analysis combines three brand-specific CSV files:

- `nykaa_campaign_data.csv`
- `purplle_campaign_data.csv`
- `tira_campaign_data.csv`

Each file contains **55,555 records and 16 original attributes**, giving a combined dataset of **166,665 campaign records**.

### Dataset fields

| Field | Description |
|---|---|
| Campaign_ID | Unique campaign identifier |
| Campaign_Type | Type of marketing campaign |
| Target_Audience | Intended target audience |
| Duration | Campaign duration |
| Channel_Used | Marketing channel or channels used |
| Impressions | Number of impressions |
| Clicks | Number of clicks |
| Leads | Number of leads generated |
| Conversions | Number of conversions |
| Revenue | Revenue recorded for the campaign |
| Acquisition_Cost | Campaign acquisition cost |
| ROI | Recorded return on investment |
| Language | Language used in the campaign |
| Engagement_Score | Campaign engagement score |
| Customer_Segment | Customer segment associated with the campaign |
| Date | Campaign date |

### Dataset dimensions

| Parameter | Value |
|---|---:|
| Total campaign records | 166,665 |
| Brands | 3 |
| Records per brand | 55,555 |
| Original attributes | 16 |
| Campaign types | 5 |
| Customer segments | 5 |
| Target audience categories | 5 |
| Languages | 4 |
| Marketing channels | 6 |
| Date range | 1 July 2024 – 24 June 2025 |

---

## Tools and Technologies

- **Power BI Desktop** – Data modelling, interactive dashboard development, and visual analysis
- **Power Query** – Data import, transformation, cleaning, and consolidation
- **DAX (Data Analysis Expressions)** – Measures and calculated metrics
- **CSV** – Source data format

---

## Data Preparation and Cleaning

The three brand-specific datasets were consolidated into a single dataset to enable comparative analysis.

Key preparation steps included:

1. Imported the three CSV datasets into Power BI.
2. Appended the datasets into one consolidated table.
3. Retained a brand identifier to distinguish Nykaa, Purplle, and Tira.
4. Checked the original 16 fields for missing values; the source report records no missing values.
5. Checked campaign identifiers; the combined dataset contains unique Campaign_ID values.
6. Interpreted the Date field as a date for time-based analysis.
7. Prepared the channel information for channel-level analysis.

**Data considerations:**
- Campaign duration ranges from 5 to 30 days.
- `Channel_Used` may contain multiple comma-separated channel names. Channel-level campaign counts and metrics therefore overlap and should not be added together as if the channels were mutually exclusive.
- June 2025 is a partial month because the dataset ends on 24 June 2025.
- Funnel ratios describe aggregate dataset relationships and are not independently validated customer-journey attribution.

---

## Analysis Performed

### 1. Overall Marketing Performance

Evaluated the combined marketing funnel and campaign-level averages.

| Metric | Aggregate result |
|---|---:|
| Impressions | Approximately 9.18 billion |
| Clicks | Approximately 780.39 million |
| Leads | Approximately 311.92 million |
| Conversions | Approximately 171.51 million |
| Revenue | Approximately 85.65 billion dataset monetary units |

**Funnel metrics:**

- Click-through rate (CTR): **8.50%**
- Leads-to-clicks ratio: **39.97%**
- Conversions-to-leads ratio: **54.99%**

### 2. Brand-wise Performance

| Metric | Nykaa | Purplle | Tira |
|---|---:|---:|---:|
| Campaigns | 55,555 | 55,555 | 55,555 |
| Impressions (B) | 3.060 | 3.059 | 3.057 |
| Clicks (M) | 260.45 | 260.14 | 259.80 |
| Conversions (M) | 57.38 | 57.13 | 57.01 |
| Revenue (B) | 28.656 | 28.540 | 28.454 |
| Average revenue | 515,820 | 513,731 | 512,169 |
| Average ROI | 2.714 | 2.683 | 2.675 |
| CTR | 8.51% | 8.50% | 8.50% |

**Finding:** Nykaa marginally leads the comparison in total revenue, average revenue per campaign, and average ROI. The differences between brands are relatively small.

### 3. Campaign Type Performance

| Campaign type | Campaigns | Average revenue | Average ROI |
|---|---:|---:|---:|
| Paid Ads | 33,283 | 517,938 | 2.715 |
| Social Media | 33,179 | 515,468 | 2.708 |
| Email | 33,493 | 514,214 | 2.693 |
| SEO | 33,207 | 512,112 | 2.688 |
| Influencer | 33,503 | 509,828 | 2.649 |

**Findings:**
- Paid Ads records the highest average revenue and average ROI.
- Social Media records the highest average engagement score (13.81).
- Email records the highest total conversions among campaign types, at approximately 34.47 million.
- Influencer campaigns have the lowest average revenue and ROI in this comparison.

### 4. Customer Segment Analysis

| Customer segment | Conversions (M) | Conversion share | Average ROI |
|---|---:|---:|---:|
| Youth | 34.53 | 20.13% | 2.689 |
| College Students | 34.51 | 20.12% | 2.707 |
| Working Women | 34.48 | 20.10% | 2.711 |
| Tier 2 City Customers | 34.12 | 19.89% | 2.692 |
| Premium Shoppers | 33.86 | 19.74% | 2.653 |

**Finding:** Youth records the highest conversion volume, while Working Women have the highest average ROI among the customer segments. Conversion contribution is relatively balanced across all five segments.

### 5. Target Audience Analysis

Premium Shoppers lead the target-audience comparison with approximately **34.65 million conversions** and an average ROI of **2.715**.

Target audience and customer segment are separate dataset classifications and should not be treated as interchangeable.

### 6. Marketing Channel Analysis

| Channel | Campaigns mentioning channel | Average revenue | Average ROI |
|---|---:|---:|---:|
| Email | 55,590 | 516,302 | 2.730 |
| Instagram | 55,599 | 517,269 | 2.722 |
| Google | 55,576 | 511,563 | 2.689 |
| Facebook | 55,578 | 513,293 | 2.680 |
| WhatsApp | 55,455 | 513,382 | 2.678 |
| YouTube | 55,583 | 512,242 | 2.670 |

**Findings:**
- Instagram has the highest average revenue among campaigns mentioning a channel.
- Email has the highest average ROI.
- YouTube has the lowest average ROI in this comparison.

Channel groups overlap because a campaign can mention multiple channels. These figures do not isolate the incremental contribution of an individual channel.

### 7. Language-wise Performance

| Language | Campaigns | Revenue (B) | Conversions (M) | Average ROI |
|---|---:|---:|---:|---:|
| Hindi | 41,745 | 21.477 | 43.12 | 2.713 |
| Tamil | 41,649 | 21.447 | 42.96 | 2.707 |
| English | 41,626 | 21.419 | 42.75 | 2.693 |
| Bengali | 41,645 | 21.307 | 42.68 | 2.649 |

**Finding:** Hindi campaigns record the highest revenue, conversion volume, and average ROI among the four language groups.

### 8. Monthly Performance

- **August 2024** records the highest monthly revenue at approximately 7.756 billion dataset monetary units.
- **February 2025** records the highest average ROI at 2.758.
- **April 2025** records the lowest average ROI among the complete months shown.
- June 2025 is a partial month and is not directly comparable with complete months.

---

## Key Business Insights

1. Nykaa marginally outperforms Purplle and Tira in revenue and average ROI.
2. Paid Ads is the strongest campaign type based on average revenue and average ROI.
3. Social Media has the highest average engagement score.
4. Youth contributes the highest conversion volume among customer segments.
5. Working Women record the highest average ROI among customer segments.
6. Premium Shoppers lead the target-audience comparison in conversion volume and average ROI.
7. Email has the highest average ROI among campaigns mentioning a channel, while Instagram has the highest average revenue.
8. Hindi campaigns lead the language-wise comparison in revenue and average ROI.
9. August 2024 has the highest monthly revenue, whereas February 2025 has the highest average ROI.
10. The report identifies negative recorded ROI in **23.71% of campaigns**, indicating an opportunity to investigate underperforming campaigns.

---

## Business Recommendations

Based on the observed patterns:

- **Campaign allocation:** Investigate the performance of Paid Ads and Social Media when planning campaign budgets. Consider campaign objectives and comparable costs before reallocating spend.
- **Channel strategy:** Examine Email campaigns for ROI and Instagram campaigns for revenue performance.
- **Audience targeting:** Develop targeted strategies for Youth, Working Women, and Premium Shoppers, using their distinct conversion and ROI patterns.
- **Language strategy:** Study the stronger aggregate performance of Hindi and Tamil campaigns while considering regional demand, audience size, and campaign costs.
- **Performance monitoring:** Track monthly revenue, conversions, and ROI to identify changes in campaign effectiveness.
- **ROI improvement:** Review campaigns with negative recorded ROI to identify possible issues in targeting, cost, channel selection, or campaign execution.
- **Brand-specific planning:** Use brand-level and language-channel comparisons to develop campaign strategies suited to each brand rather than applying one common approach.

These recommendations are based on patterns in the available dataset; they do not establish causal impact or prove that one channel or campaign type will perform better in every situation.

---

## Power BI Dashboard

The interactive Power BI dashboard brings together key performance indicators, monthly trends, campaign comparisons, and filters.

Dashboard elements include:

- Total clicks
- Average ROI
- Click-through rate (CTR)
- Average engagement score
- Average revenue
- Monthly ROI and revenue trends
- Average revenue by campaign type
- Customer segment distribution
- Filters for brand, year, language, and marketing channel

**To view the dashboard:** Open the `.pbix` file in Power BI Desktop.

---

## Project Outcome

The project provides a consolidated performance view of **166,665 marketing campaign records** across three brands. It combines marketing funnel analysis, brand benchmarking, campaign-type comparisons, audience analysis, channel and language evaluation, and monthly trend analysis.

The findings can support more informed decisions around campaign monitoring, audience targeting, channel evaluation, and marketing resource allocation.

---

## Repository Structure

A suggested repository structure:

```text
Multi-Brand-Marketing-Campaign-Performance-Analysis/
│
├── data/
│   ├── nykaa_campaign_data.csv
│   ├── purplle_campaign_data.csv
│   └── tira_campaign_data.csv
│
├── dashboard/
│   └── Multi-Brand-Marketing-Campaign-Performance.pbix
│
├── report/
│   └── Multi_Brand_Marketing_Campaign_Analysis_PowerBI_Report.pdf
│
└── README.md
```

*The structure above is a suggested organisation. Adjust file and folder names to match the files actually included in your repository.*

---

## Skills Demonstrated

- Business Intelligence
- Marketing Analytics
- Data Cleaning and Transformation
- Power Query
- Data Modelling
- DAX
- KPI Development
- Data Visualisation
- Exploratory Data Analysis
- Comparative and Trend Analysis
- Business Insights and Recommendations
- Power BI Dashboard Development

---

## Conclusion

This project demonstrates how Power BI can be used to transform multiple campaign datasets into an integrated marketing performance analysis. By comparing brands, campaign types, customer groups, channels, languages, and monthly trends, the analysis highlights performance differences and potential areas for improvement.

The project strengthened practical skills in data preparation, analytical thinking, dashboard development, and translating quantitative findings into business recommendations.

---

## Author

**Subarna Masanta**

- GitHub: [Subarna-Masanta](https://github.com/Subarna-Masanta)
- Project Repository: [Multi-Brand Marketing Campaign Performance Analysis](https://github.com/Subarna-Masanta/Multi-Brand-Marketing-Campaign-Performance-Analysis_POWERBI_POWERQUERY)
