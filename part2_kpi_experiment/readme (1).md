**Part 2: KPI Framework, Business Experiment Analysis & Decision Recommendation**

**Business Context**:

This project analyzes whether the new onboarding campaign performs better than the existing onboarding process.

The analysis compares the Control and Treatment groups using business KPIs such as paid conversion rate, engagement score, refunds, revenue and support tickets.

Based on these results, a recommendation is made on whether the new onboarding should be launched to all users.

**North Star metric**:

Paid Conversion Rate - As the company's main objective is to convert more users into paying customers.

Other possible options - engagement & trial starts

**KPI Tree**:

Paid Conversion Rate

|

Paid Conversion Rate

ARPU

Trial Start Rate

Landing page visit rate

Monetization quality

Activation journey

Acquistion quality

**Hypothesis:**

**Null Hypothesis:**

The paid conversion rate is the same for both groups.

**Alternative Hypothesis (H₁):**

The Treatment group has a higher paid conversion rate than the Control group.


**Key findings**

Treatment improved paid conversion from **3.17%** to **6.99%**. The absolute lift is **3.82%** and the relative lift is **120.3%**. The p-value from the two-proportion z-test is **0.0011**, so the improvement is statistically significant at the 5% level.

The main watch-out is that support ticket rate increased from **0.22** to **0.37** tickets per user. So my recommendation is to roll out the treatment, but not blindly. It should be monitored for support load and refund issues.

**KPI dashboard**

Total sales are **₹217,017,652** and total profit is **₹33,306,313**, giving a profit margin of **15.3%**. The KPI tree shows that profit is mainly driven by sales volume, average order value, discounting, returns, and category/region mix.

**Regression**

The regression model explains **85.5%** of variation in monthly sales. I would treat this as a useful directional model, not as a perfect prediction engine. It helps show which drivers move together with sales.


**Repository Structure**
```text
part2_kpi_experiment/
├── data/
│   └── campaign_experiment_data.xlsx
├── analysis/
│   ├── experiment_analysis.xlsx
│   └── hypothesis_test_notes.md
├── outputs/
│   ├── kpi_tree.png
│   ├── experiment_summary.xlsx
│   └── recommendation_memo.md
├── screenshots/
│   ├── summary_metrics.png
│   ├── hypothesis_test_output.png
│   └── kpi_tree_preview.png
└── README.md
```
**Recommendation:**

The Treatment group achieved a higher paid conversion rate compared to the Control group.

The hypothesis test also shows that this improvement is statistically significant.

However, the Treatment group also recorded higher support tickets and refund requests.

Therefore, recommendation is to launch the campaign in phases while monitoring these guardrail metrics before rolling it out to all users.

