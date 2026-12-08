# Mock Interview Reflection — Stanley Wanyoike Ngugi

- **Session Details:** Peer Mock Interview — PLP Data Analytics Cohort (20-minute live practice session, December 8, 2026)
- **Focus Areas:** SQL (`LEFT JOIN`), handling missing data, mean vs. median, $p$-value interpretation, investigating a sudden drop in sales/TPV, and two STAR behavioural stories (PesaPap pre-signup timestamp validation and Duka agent data cleanup / H1 revenue analysis).

## What Went Well
- **Structured problem-solving on the sales-drop case:** Starting with data-completeness checks (ruling out partial-month extract cutoffs like PesaPap's June 13 cutoff) before breaking volume into order count vs. average order value and slicing by product/branch came across clearly and logically.
- **Concrete, project-backed STAR stories:** Grounding both behavioural answers in specific analytical findings—catching the `31.1%` (`KES 5.02M`) pre-signup timestamp anomaly in PesaPap and tracing `94%` of Duka's April-to-June revenue drop to laptops while cleaning `612` raw agent records—kept answers credible and easy to follow.
- **Clear technical explanations with real examples:** Explaining `LEFT JOIN` via unmatched inactive users (`57` PesaPap users with zero transactions) and pairing $p$-values (`p = 0.0061`) with confidence intervals made technical answers practical rather than textbook-only.

## What I Will Improve
- **Tightening STAR setup time:** In my first STAR story, I spent slightly too long describing the dataset schema before getting to my validation action and decision. Aiming for under 25 seconds on Situation + Task will leave more room for impact.
- **Stating top hypotheses upfront:** On the sudden sales-drop question, I listed all diagnostic slices sequentially rather than calling out my top two hypotheses (partial-period cutoffs and category-specific stock/demand drops) right at the start.
- **Plain-English statistical caveats:** Practice explaining Sample Ratio Mismatch (`p = 0.0374`) and why median (`31.0` days) beats mean (`35.6` days) on skewed distributions in one concise sentence for non-technical stakeholders.

## Concrete Practice Plan
1. **90-second STAR drills (Dec 9–11, 2026):** Time both behavioural stories (PesaPap timestamp validation and Duka agent cleanup / H1 revenue drop) out loud twice daily until each fits cleanly within 90 seconds.
2. **Daily SQL & case warm-ups (15–20 mins/day through Dec 15, 2026):** Solve two SQL `LEFT JOIN` / aggregation problems per day and practice opening metric-drop cases with a clear 3-step structure (data check → decomposition → segmentation).
3. **Follow-up peer mock round (Dec 13, 2026):** Run one more 20-minute timed session focused specifically on live SQL query walkthroughs and concise executive recommendations.
