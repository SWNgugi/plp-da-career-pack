# Data Analytics Interview Preparation — Stanley Wanyoike Ngugi

## Five Technical Questions

### 1. Explain a `LEFT JOIN` and when to use it.
A `LEFT JOIN` keeps every row from the left table and brings in matching rows from the right table, filling `NULL`s where there is no match. In PesaPap, left-joining `users` to `transactions` on `user_id` and filtering `WHERE t.txn_id IS NULL` identifies the `57` registered users who never made a transaction.

### 2. How do you handle missing data?
First I inspect how much is missing, across which segments, and whether it is random or systematic. Rather than blindly dropping rows and biasing totals, I flag or impute appropriately based on business logic—such as imputing `20` missing amounts and keeping `7` unknown-agent (`AG099`) records as `"Unknown"` in the Duka agent cleanup—while logging every rule for auditability.

### 3. When is the median better than the mean?
Use the median when data is skewed or contains outliers, because extreme values pull the mean away from what is typical. For example, pre-signup transaction lags ranged up to `105` days (mean `35.6` days vs. median `31.0` days), making the median a cleaner summary of typical delay.

### 4. What does a $p$-value mean?
A $p$-value is the probability of observing a result at least as extreme as your sample data assuming the null hypothesis ($H_0$) is true—not the probability that $H_0$ is true. In the PesaPap A/B test, Group B vs. Group A had a `+3.34` percentage-point lift (`p = 0.0061`), which I pair with the `95%` confidence interval (`+1.01%` to `+5.67%`) and sample-ratio check (`p = 0.0374`) before recommending rollout.

### 5. How would you investigate a sudden drop in sales or TPV?
Start by checking data completeness, extract dates, and tracking/ETL changes (such as partial months in PesaPap or Duka). Next, break volume down into active customers, order frequency, and average order value, then slice by product, branch/county, channel, and new vs. returning users (as in Duka H1 2026, where laptops drove `94%` of the April-to-June revenue drop).

---

## Two Behavioural Stories (STAR Method)

### Story 1: Catching a Pre-Signup Timestamp Anomaly in PesaPap
- **Situation:** While building PesaPap's growth analytics scorecard across `12,000` transactions (`KES 15.98M` TPV) and `3,000` users, date validation revealed transactions dated earlier than the user's `signup_date`.
- **Task:** Quantify the issue, protect downstream metrics from distortion, and give leadership and engineering a clear path forward.
- **Action:** I ran SQL and pandas validation checks showing `3,737` transactions (`31.1%`, worth `KES 5.02M`) preceded signup—rising from `2.7%` in January to `61.5%` in April. I kept all transactions in TPV with a `pre_signup` flag so payment volume wasn't understated, grounded RFM and cohort retention strictly on transaction dates, avoided unreliable signup-to-first-transaction metrics, and documented the discrepancy for the data owner.
- **Result:** Delivered transparent KPIs and a clean A/B test evaluation while pinpointing a systematic logging issue across `58.3%` of users for engineering to fix.

### Story 2: Cleaning Unreliable Agent Data & Pinpointing a Revenue Dip in Duka
- **Situation:** Across the Duka analytics projects, I worked with messy mobile-money agent transaction records alongside H1 2026 retail sales data (`1,000` orders, `KES 71.8M` revenue) that showed revenue sliding from April (`KES 13.5M`) to June (`KES 10.9M`).
- **Task:** Clean the raw agent extract without losing valid records or distorting totals, and give decision-makers a clear explanation of what drove the H1 revenue drop.
- **Action:** For the agent dataset, I built a reproducible pandas cleaning workflow that removed `12` duplicate rows (`612` to `600` records), imputed `20` missing amounts, retained `7` unknown-agent (`AG099`) rows under `"Unknown"`, and flagged `40` outliers. For the H1 sales review, I cross-checked order totals and broke revenue down by product category and month.
- **Result:** Produced a clean, auditable agent dataset and showed that laptops accounted for `94%` of the April-to-June revenue decline (dropping from `KES 8.1M` to `KES 5.7M` while other lines held steady), focusing second-half recommendations on laptop stock and promotion.
