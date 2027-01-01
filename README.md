# Marketing Campaign Performance & Optimizations
<img width="2560" height="1440" alt="Thumbnail@2x" src="https://github.com/user-attachments/assets/a0fa042b-62f8-4561-9ef6-7adf90b5eff1" />

# Table Of Content

1. [Overview](#overview)
2. [Data Source](#data-source)
3. [Data Analytics Workflow & Tools](#data-analytics-workflow--tools)
4. [Data Cleaning](#data-cleaning--preparation)
5. [Analysis Method & Feature Engineering](#analysis-method--feature-engineering)
6. [Dashboard](#dashboard)
7. [A/B Testing – Key Findings](#ab-testing--key-findings)
8. [Aggregate Funnel Analysis – Key Findings](#aggregate-funnel-analysis--key-findings)
9. [Marketing Cost Efficiency – Key Findings](#marketing-cost-efficiency--key-findings)
10. [Conclusion](#conclusion)
11. [Recommendations](#recommendations)

# **OVERVIEW**

This project focuses on evaluating marketing campaign performance through a comparative analysis of Control and Test Groups using an A/B testing approach. The analysis aims to understand how campaign variations influence marketing engagement, purchase activity, funnel performance, and advertising cost efficiency.

Using daily aggregated campaign data obtained from Kaggle, the project applies Python for data cleaning, data preparation, and analytical processes. The analysis consists of three main areas: A/B Testing, Funnel Stage Analysis, and Marketing Cost Efficiency Analysis. The results are further presented through interactive dashboards and visualizations using Looker Studio.

Ultimately, this project aims to identify meaningful performance differences between the two campaign groups, uncover potential areas for improvement across the marketing funnel, and provide data-driven recommendations to support better marketing campaign optimization.

**PROJECT OBJECTIVES**

**A. A/B TESTING**

To compare the overall marketing performance of the Control and Test Groups

**B. FUNNEL STAGE ANALYSIS**

To examine aggregate activity patterns across different marketing funnel stages

**C. MARKETING COST EFFICIENCY ANALYSIS**

To evaluate and compare advertising cost efficiency between the Control and Test Groups

**KEY BUSINESS QUESTIONS**

- **A/B TESTING**

1. Which campaign group demonstrates a higher Click-Through Rate (CTR)?
2. Which campaign group generates a higher Click-to-Purchase Rate?
3. How do the Control and Test Groups differ in their Add-to-Cart Rate?
4. Which campaign group demonstrates stronger overall observed engagement and purchase conversion performance?

- **FUNNEL STAGE ANALYSIS**

1. How does aggregate activity volume differ across each funnel stage between the Control and Test Groups?
2. How do stage-to-stage activity ratios compare between the two campaign groups?
3. At which funnel stages do the largest differences in aggregate activity patterns occur?
4. Which funnel stages should be prioritized for further investigation and potential optimization?

- **MARKETING COST EFFICIENCY ANALYSIS**

1. How do advertising costs differ between the Control and Test Groups in terms of CPC, CPM, and CPA?
2. Which campaign group generates website clicks at a lower cost?
3. Which campaign group demonstrates better cost efficiency in generating purchases?

# **DATA SOURCE**

**Platform:** Kaggle

**Dataset:** A/B Testing Dataset

| **Source Table** | **Definition** | **Columns** |
| --- | --- | --- |
| `control` | Represents the group exposed to the original marketing campaign, serving as the baseline for evaluating campaign performance. | 10 columns |
| `test` | Represents the group exposed to the alternative marketing campaign, used to assess whether the campaign variation delivers better performance compared to the Control Group. | 10 columns |

**Data Range:** 01-08-2019 to 30-08-2019 (One Month)

# **DATA ANALYTICS WORKFLOW & TOOLS**
<img width="1774" height="887" alt="Data Analytics Workflow Infographic" src="https://github.com/user-attachments/assets/06fd947e-4d0a-4281-b55c-1acae7af438f" />

**Tools:** Python (`Pandas`, `NumPy`, `Matplotlib`, `Seaborn`), Looker Studio (Dashboard and Visualization)

# **DATA CLEANING & PREPARATION**

The raw dataset consisted of two separate CSV files representing the **Control Group** and **Test Group**, each containing 30 daily records covering August 1–30, 2019.

The following data cleaning and preparation steps were performed using Python (Pandas):

**1. Data Import & Backup**\
    Imported both datasets into \`Pandas` DataFrames and created copies of the original data to preserve the raw datasets for reference.

**2. Column Standardization**\
   Renamed the original column names into lowercase and consistent formats to improve readability and simplify further analysis.

**3. Date Formatting**\
   Converted the date column from string format into Pandas datetime format to support date-based operations and comparisons.

**4. Missing Value Handling**\
   Identified seven missing values in the Control Group, all occurring on August 5, 2019, across campaign activity metrics. To maintain a consistent comparison period, **August 5 was excluded from both datasets**. The original raw data was preserved.

**5. Data Type** \
   Converted campaign performance metrics into integer data types after handling missing values to ensure consistency and accuracy in subsequent calculations.

**6. Data Validation**\
   Conducted validation checks to confirm that:

- No duplicate records remained.
- No missing values remained in the cleaned datasets.
- Both datasets covered the same date range.
- Each dataset contained 29 daily records.

**7. Dataset Consolidation & Export**\
   Combined the cleaned `Control` and `Test` datasets into a single dataset containing 58 records and 10 columns. Exported the cleaned datasets separately and the consolidated dataset into CSV files for subsequent analysis.

**Final Output**

- **Control Group:** 29 records, 10 columns.
- **Test Group:** 29 records, 10 columns.
- **Combined Dataset:** 58 records, 10 columns.
- **Final Data Quality:** No missing values or duplicate records.

# **ANALYSIS METHOD & FEATURE ENGINEERING**

- **A/B TESTING**

A/B Testing is used to compare the performance of the Control Group and Test Group to identify differences in campaign effectiveness.

The analysis focuses on key performance indicators (KPIs), including Click-Through Rate (CTR), Click-to-Purchase Rate, Add-to-Cart Rate, Cost Per Click (CPC), Cost Per Mille (CPM), and Cost Per Acquisition (CPA). Relative lift is also calculated to measure the percentage difference in performance between the two groups.

- **Aggregate Funnel Analysis**

Aggregate Funnel Analysis is used to evaluate campaign activity across different stages, identify potential drop-off points, and assess stage-to-stage conversion ratios.

The analysis follows these activity stages:

**Website → Clicks → Searches → View Content → Add to Cart → Purchase**

**Note:** Since the dataset contains aggregated daily activity rather than individual user-level journeys, the analysis focuses on aggregate stage-to-stage ratios rather than tracking sequential conversion behavior of individual users.

- **Feature Engineering**

Feature engineering is performed to derive additional metrics from the existing campaign data, enabling a more comprehensive evaluation of campaign performance.

1. **CTR:** Measures the proportion of website clicks relative to impressions.
2. **Click-to-Purchase Rate:** Measures purchases relative to website clicks.
3. **Add-to-Cart Rate:** Measures add-to-cart activities relative to website clicks.
4. **CPC:** Measures advertising cost per website clicks.
5. **CPM:** Measures advertising cost per 1,000 impressions.
6. **CPA:** Measures advertising cost per purchase.
7. **Relative Lift:** Measures the percentage difference in KPI performance between the Control and Test Groups.

- **Final Analytical Tables**

| **Name** | **Definition** | **Used For** |
| --- | --- | --- |
| `Marketing Performance Summary` | A consolidated summary of total marketing campaign activities and advertising spend for both Control and Test Groups. | To compare overall campaign performance |
| `KPI Summary` | A summary of key performance indicators, including CTR, Click-to-Purchase Rate, and Add-to-Cart Rate, calculated for each campaign group. | To evaluate and compare campaign engagement and conversion performance between the Control and Test Groups. |
| `Funnel Activity Comparison Summary` | A comparative summary of aggregate activity volumes and stage-to-stage activity ratios across the defined funnel stages for both campaign groups. | To identify differences in funnel activity patterns |
| `Marketing Cost Summary` | A summary of advertising cost efficiency metrics, including CPC, CPM, and CPA, for both campaign groups. | To evaluate advertising expenditure efficiency |

# **Dashboard**
<img width="1110" height="914" alt="Screenshot 2027-01-01 105502" src="https://github.com/user-attachments/assets/85b15b69-3e11-4e85-8779-9aea44d3cddf" />

# **A/B TESTING – KEY FINDINGS**

**Overview**

The Control Group demonstrated better overall conversion performance and marketing cost efficiency compared to the Test Group.

Although the Test Group achieved a significantly higher CTR (+69.82%), this did not translate into stronger downstream conversion performance. Its Click-to-Purchase Rate was 13.58% lower, while its Add-to-Cart Rate was 40.42% lower than the Control Group.

Furthermore, the Control Group achieved a lower CPM (-40.14%) and CPA (-12.15%), indicating more efficient advertising expenditure in terms of impression costs and purchase acquisition costs.

**Marketing Performance Summary**

| **Element** | **Control** | **Test** |
| --- | --- | --- |
| spend | 66.818 | 74.595 |
| impressions | 3.177.233 | 2.123.249 |
| reach | 2.576.503 | 1.509.609 |
| website_clicks | 154.303 | 175.107 |
| searches | 64.418 | 70.463 |
| view_content | 56.370 | 54.882 |
| add_to_cart | 37.700 | 25.490 |
| purchase | 15.161 | 14.869 |

**KPI Summary**

| **Metrics** | **Control** | **Test** | **Relative Lift (%)** |
| --- | --- | --- | --- |
| **CTR (%)** | 4.86 | 8.25 | 69.82 |
| **Click-to-Purchase Rate (%)** | 9.83 | 8.49 | -13.58 |
| **CPC (USD)** | 0.43 | 0.43 | -1.62 |
| **CPM (USD)** | 21.03 | 35.13 | 67.06 |
| **CPA (USD)** | 4.41 | 5.02 | 13.83 |
| **Add-to-Cart Rate (%)** | 24.43 | 14.56 | -40.42 |

#### **Conversion Performance: Control vs Test Groups**
<img width="803" height="410" alt="PROJECT 2_Untitled Page_Bar chart (2)" src="https://github.com/user-attachments/assets/81a3096c-e8fc-4365-928e-38f1424cf1af" />


#### **Daily Purchase Trends**
<img width="803" height="393" alt="PROJECT 2_Untitled Page_Line chart" src="https://github.com/user-attachments/assets/34ce00df-24c6-40f5-ba3e-123e50cd1ce2" />

### **The Insights:**

### **1. Higher CTR Does Not Translate into Better Conversion Performance**

The Test Group achieved a 69.82% higher CTR compared to the Control Group. However, this did not translate into stronger downstream conversion performance. The Test Group recorded a 13.58% lower Click-to-Purchase Rate and a 40.42% lower Add-to-Cart Rate compared to the Control Group. This suggests that generating more clicks does not necessarily lead to higher purchase-related activity.

### **2. Control Group Demonstrates Stronger Downstream Conversion Performance**

The Control Group recorded a Click-to-Purchase Rate of 9.83%, compared to 8.49% in the Test Group. Furthermore, its Add-to-Cart Rate reached 24.43%, while the Test Group recorded only 14.56%. This indicates that the Control Group demonstrated stronger downstream conversion ratios relative to website clicks.

Overall, the findings suggest that a higher click-through rate does not necessarily translate into better conversion performance or marketing efficiency.

**LIMITATION & FURTHER OBSERVATION**

- The analysis is based on a 29-day observation period, which may not fully capture the consistency of campaign performance over a longer period. Although the Control Group demonstrated better observed conversion performance and marketing cost efficiency, the findings should be interpreted cautiously before making a definitive campaign decision.
- August 5, 2019, was excluded from both the Control and Test Groups due to incomplete data availability. Although the advertising spend value was available, the missing activity metrics prevented a complete and reliable evaluation of campaign performance for that day.
- The analysis focuses on descriptive performance comparisons between the Control and Test Groups using aggregated daily data. Formal user-level hypothesis testing was not conducted because individual-level observations and unique user counts were unavailable. Therefore, the observed differences should not be interpreted as statistically significant or as definitive evidence of causal campaign effects.

# **AGGREGATE FUNNEL ANALYSIS – KEY FINDINGS**

**Overview**

The Aggregate Funnel Analysis indicates that the Control Group demonstrated stronger activity ratios across the initial funnel stages, while the Test Group achieved a higher activity ratio at the final Add-to-Cart-to-Purchase transition.

However, the A/B Testing results show that the Control Group maintained a higher overall Click-to-Purchase Rate (9.83% vs. 8.49%). This suggests that the stronger final-stage activity ratio observed in the Test Group was not sufficient to offset its lower activity ratios across the preceding funnel stages.

**Funnel Activity Comparison Summary**

| **Funnel Stage** | **Control Ratio (%)** | **Test Ratio (%)** | **Relative Difference (%)** |
| --- | --- | --- | --- |
| **Website Clicks** | NaN | NaN | NaN |
| **Searches** | 41.75 | 40.24 | -3.61 |
| **View Content** | 87.51 | 77.89 | -10.99 |
| **Add to Cart** | 66.88 | 46.45 | -30.55 |
| **Purchase** | 40.21 | 58.33 | 45.05 |

**Funnel Stage Activity Comparison: Control vs Test Groups**
<img width="803" height="410" alt="PROJECT 2_Untitled Page_Bar chart (1)" src="https://github.com/user-attachments/assets/d42c6705-cb73-4a1b-b342-967451711125" />

### **The Insights:**

### **1. Control Group – Stronger Initial Funnel Activity**

The Control Group demonstrated higher activity ratios across the first three funnel transitions:

- Website Clicks → Searches: 41.75%
- Searches → View Content: 87.51%
- View Content → Add to Cart: 66.88%

These findings indicate stronger aggregate activity ratios across the initial funnel stages, suggesting better progression in campaign activities from website clicks to add-to-cart actions.

### **2. Test Group – Stronger Final-Stage Activity Ratio**

The Test Group achieved a higher Add-to-Cart-to-Purchase activity ratio of 58.33%, compared to 40.21% in the Control Group. This indicates that purchase activity was relatively higher compared to add-to-cart activity in the Test Group.

**LIMITATION**

Since the dataset records aggregated daily activities rather than individual user journeys, the analysis cannot establish whether the same users progressed through each funnel stage. Therefore, the findings provide directional insights into campaign activity patterns but should not be interpreted as a complete representation of individual customer journeys.

# **MARKETING COST EFFICIENCY – KEY FINDINGS** 

**Marketing Cost Summary**

| **Metrics** | **Control** | **Test** | **Relative Lift (%)** |
| --- | --- | --- | --- |
| **CPC (USD)** | 0.43 | 0.43 | -1.62 |
| **CPM (USD)** | 21.03 | 35.13 | 67.06 |
| **CPA (USD)** | 4.41 | 5.02 | 13.83 |

**Marketing Cost Efficiency: Control vs Test Groups**
<img width="797" height="404" alt="PROJECT 2_Untitled Page_Bar chart" src="https://github.com/user-attachments/assets/ead3d018-845c-4106-ba8b-b7eea0c77f18" />

### **The Insight:**

**1. Control Group Demonstrates Better Marketing Cost Efficiency**

Despite having a lower CTR, the Control Group demonstrated better cost efficiency across the evaluated advertising cost metrics.

Compared to the Test Group, the Control Group achieved:

1. 1.62% lower CPC.
2. 40.14% lower CPM.
3. 12.15% lower CPA.

These results indicate that the Control Group generated impressions and purchases at a lower advertising cost.

# **CONCLUSION**

Based on the analysis, the Control Group demonstrates better overall conversion performance and advertising cost efficiency compared to the Test Group. Therefore, retaining the Control Campaign is recommended based on the current findings. However, this decision should be considered preliminary, as the analysis only covers a 29-day observation period and requires further evaluation.

# **RECOMMENDATIONS**

**P0 — Maintain the Control Campaign Performance**

Continue using the Control Campaign as the main campaign, as it currently demonstrates stronger conversion performance and better advertising cost efficiency. Its performance should be monitored regularly to ensure that these results remain consistent.

**P1 — Extend the Campaign Observation Period**

Extend the observation period for both campaigns, taking into account the actual duration of the Test Campaign. A longer observation period will help determine whether the performance differences remain consistent over time and provide a more reliable basis for campaign decisions.

**P1 — Evaluate Campaign Performance Beyond Conversion Metrics**

Consider more than just conversion rates and purchase volume when evaluating campaign performance. Also assess the size of the performance differences, advertising costs, marketing activity volume, and the additional business value generated by each campaign. This will help determine whether better conversion results also lead to meaningful business benefits.

**P1 — Improve Data Availability and Granularity**

Request more detailed data from the marketing team, particularly individual user activity, unique user IDs, campaign assignments, and purchase information. Revenue and transaction value data should also be included to enable further analysis of campaign returns, including Return on Ad Spend (ROAS). More detailed data will also support a stronger evaluation of how users interact with each campaign.

**P2 — Monitor and Optimize Funnel Performance**

Continue monitoring the funnel stages that show differences between the two campaigns. Pay particular attention to the earlier funnel stages in the Test Group and the Add-to-Cart to Purchase stage in the Control Group. These areas can be investigated further to identify opportunities to improve user activity and encourage more completed purchases.

#### **Google Collab (Cleaning & Analysis):** https://colab.research.google.com/drive/16xZCbTiqNuFHijSR0Ee556k6S-GoOn7v?usp=sharing
#### **Dashboard & Visualization:** https://datastudio.google.com/reporting/068b3954-7adf-4e33-bd90-7bb44d890f9e
