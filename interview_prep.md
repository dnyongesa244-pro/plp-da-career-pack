# Data Analytics Interview Preparation — Daniel Nyongesa

These are concise interview answers grounded in my PLP analytics projects. The behavioral responses use the STAR method: Situation, Task, Action, and Result.

## Technical Questions

### 1. What is a `LEFT JOIN`, and when would you use it instead of an `INNER JOIN`?

A `LEFT JOIN` returns every row from the left table and any matching rows from the right table. If there is no match, the right-table columns are `NULL`. An `INNER JOIN` returns only rows with a match in both tables. I use a `LEFT JOIN` when I need to preserve the full population—for example, all registered users, including users with no transactions—or when checking for missing relationships. I take care not to filter right-table columns in a `WHERE` clause in a way that unintentionally removes unmatched rows.

### 2. How do you handle missing data?

First, I measure how much data is missing, where it is missing, and whether the pattern is related to other fields or groups. I check the source and business meaning before choosing a treatment. Depending on the use case, I may correct an upstream issue, exclude a small number of records when justified, impute with a suitable statistic or model, or retain a missing-value indicator. I compare results before and after treatment, document assumptions, and avoid imputing values when doing so would create misleading conclusions.

### 3. What is the difference between the mean and median, and when would you use each?

The mean is the sum of values divided by their count; the median is the middle value after sorting. The mean uses every value and is useful for fairly symmetric data, but extreme values can pull it up or down. The median is more resistant to outliers and is often a better description of a skewed distribution, such as transaction amounts or income. I would inspect the distribution and report the measure that best represents the question, sometimes showing both.

### 4. What does a p-value mean?

A p-value is the probability, assuming the null hypothesis and the statistical model are true, of observing results at least as extreme as the results measured. A small p-value can be evidence against the null hypothesis, but it is not the probability that the null hypothesis is true and does not measure practical importance. I interpret it alongside the effect size, uncertainty, sample size, test assumptions, and the decision context.

### 5. How would you investigate a sudden drop in sales?

I would first confirm the drop is real by checking date ranges, refresh times, missing records, duplicated transactions, and changes in metric definitions. Then I would quantify when and where it began, segmenting by product, region, channel, and customer type, and compare with prior periods while accounting for seasonality and working-day differences. I would check relevant operational factors such as stock availability, pricing, promotions, and tracking changes, then validate likely explanations with stakeholders and source data. I would summarize the evidence, distinguish correlation from cause, and recommend a targeted next step with a way to measure its impact.

## Behavioral Questions — STAR Stories

### 1. Tell me about a time you worked through a complex data problem.

**Situation:** For my PLP capstone, I analyzed multiple waves of World Bank Global Findex data from 2011 to 2024 to understand financial inclusion and mobile money.

**Task:** I needed to prepare comparable data across waves and produce findings that could be explained clearly without overstating what the data showed.

**Action:** I cleaned, normalized, and audited the records with Python and SQLite, compared account-ownership measures across the available benchmarks, and examined within-economy gaps by education, income, and gender. I then organized the results into an interactive dashboard and executive workbook, noting the limits of comparisons and causal interpretation.

**Result:** The analysis measured a 26.25-percentage-point increase in global account ownership, from 44.32% to 70.57%, and highlighted gaps of 18.4 percentage points by education, 12.5 by income, and 6.1 by gender. I used those findings to frame recommendations around tiered KYC, digital financial literacy, and agent liquidity.

### 2. Tell me about a time you used analysis to inform a recommendation.

**Situation:** In a PesaPap fintech analytics project, I examined user and transaction data alongside an A/B conversion experiment.

**Task:** I needed to assess the reported conversion difference and provide a recommendation that considered data quality as well as the headline result.

**Action:** I built a reproducible analysis in Python and SQLite, checked signup-date quality and group composition, calculated conversion results, and reviewed available revenue and margin fields. I made the group imbalance and missing margin data explicit rather than treating the conversion result alone as proof of business impact.

**Result:** Group B showed a 31.96% relative conversion lift in the analysis, but the signup-group imbalance and missing margin fields limited the conclusion. I recommended validating unit economics in a controlled pilot before a full rollout.
