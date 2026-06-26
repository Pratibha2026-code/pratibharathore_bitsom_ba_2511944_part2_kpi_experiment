# Part 2: KPI Framework, Business Experiment Analysis & Decision Recommendation

## Repository Structure

```
part2_kpi_experiment/
├── data/
│   └── campaign_experiment_data.xlsx        # Raw experiment dataset
├── analysis/
│   ├── experiment_analysis.xlsx             # Cleaned data + quality checks
│   └── hypothesis_test_notes.md             # Hypothesis framing & test results
├── outputs/
│   ├── kpi_tree.png                         # KPI tree visualization
│   ├── experiment_summary.xlsx              # Full metrics comparison
│   └── recommendation_memo.md              # Executive recommendation
├── screenshots/
│   ├── summary_metrics.png                  # Control vs Treatment metrics
│   ├── hypothesis_test_output.png           # Test calculation evidence
│   └── kpi_tree_preview.png                # KPI tree image
└── README.md
```

---

## Business Context

A subscription-based digital product company launched a new onboarding and activation campaign. Users were split into:
- **Control group (693 users):** Existing onboarding experience
- **Treatment group (715 users):** New campaign experience

Leadership needs to know: **Should the treatment be launched to all users?**

---

## Dataset Description

| Column | Description |
|---|---|
| user_id | Unique user identifier |
| signup_date | Date user signed up |
| experiment_group | Control or Treatment |
| region | North / South / East / West |
| device_type | Desktop / Mobile / Tablet |
| traffic_source | Organic / Paid Search / Social / Email / Referral |
| plan_type | Free / Basic / Premium |
| visited_landing_page | Binary (1=Yes) |
| started_trial | Binary (1=Yes) |
| completed_onboarding | Binary (1=Yes) |
| converted_to_paid | Binary (1=Yes) — **Primary metric** |
| revenue_30d | Revenue generated in 30 days ($) |
| support_tickets_30d | Number of support tickets raised |
| refund_requested | Binary (1=Yes) |
| days_to_convert | Days from signup to paid conversion (null for non-converters) |
| engagement_score | Score 0–100 reflecting product engagement |

**Total records:** 1,408 raw | **After deduplication:** 1,400 clean

---

## North Star Metric Selected

**Paid Conversion Rate** — the proportion of new users who convert to a paid subscription within 30 days.

**Why:** It is the ultimate business outcome metric — the end result of the entire onboarding funnel. Every other metric (landing page visits, trial starts, onboarding completion) exists to drive this one number. A lift in paid conversion rate directly translates to increased Monthly Recurring Revenue (MRR).

---

## KPI Tree Summary

The KPI tree breaks down the North Star into three primary drivers:

1. **Funnel Progression** — Landing page visit rate → Trial start rate → Onboarding completion rate
2. **Revenue Quality** — Avg revenue per user → Avg revenue per converted user → Days to convert
3. **User Engagement** — Avg engagement score → Trial-to-onboarding conversion → Segment engagement

**Guardrail Metrics (monitored to prevent harm):**
- Support Ticket Rate (Treatment: +70% increase — flagged)
- Refund Rate (Treatment: 0.42% vs Control: 0.00%)
- Average Revenue Per Converted User (Treatment: $770 vs Control: $1,630)
- Social segment conversion (Treatment slightly underperforms)

---

## Experiment Analysis Approach

### Data Cleaning (documented in `analysis/experiment_analysis.xlsx`):

| Check | Finding | Action |
|---|---|---|
| Duplicate user IDs | 8 duplicates found | Removed, kept first occurrence |
| Missing `device_type` | 18 rows | Filled with 'Unknown' |
| Missing `traffic_source` | 24 rows | Filled with 'Unknown' |
| Missing `engagement_score` | 14 rows | Retained as NaN (excluded from averages) |
| Missing `days_to_convert` | 1,336 rows | Expected — NULL for non-converters |
| Invalid binary values | 0 found | All columns valid |
| Revenue outliers (>$5,000) | 2 rows in Control | Retained — valid high-value conversions |
| Segment distribution | Groups balanced across region, device, plan type | No action needed |

---

## Hypothesis Test Summary

- **Test:** One-tailed Two-Proportion Z-Test
- **Metric:** Paid Conversion Rate
- **H₀:** p_treatment ≤ p_control
- **H₁:** p_treatment > p_control
- **Significance Level:** α = 0.05

| Result | Value |
|---|---|
| Control conversion rate | 3.17% |
| Treatment conversion rate | 6.99% |
| Absolute lift | +3.82 percentage points |
| Relative lift | +120.3% |
| Z-Statistic | 3.2519 |
| P-Value | 0.000573 |
| **Decision** | **REJECT H₀ — Statistically Significant** |

---

## Guardrail Metrics Considered

| Metric | Control | Treatment | Risk |
|---|---|---|---|
| Support Ticket Rate | 0.219/user | 0.372/user | HIGH (p=0.000027) |
| Refund Rate | 0.00% | 0.42% | LOW-MODERATE |
| Rev per Converted User | $1,630 | $770 | MODERATE |
| Social Segment Conversion | 7.7% | 6.0% | LOW |

The significant increase in support ticket rate is the main concern before a full launch.

---

## Final Recommendation

**LAUNCH — Phased Rollout**

The Treatment campaign shows statistically significant and practically meaningful improvement in paid conversion (+3.82pp, +120% relative). All funnel metrics and engagement scores improved. However, the support ticket rate increased significantly, requiring a phased approach:

1. Launch to all segments **except Social traffic** immediately
2. Investigate support ticket root causes pre-launch
3. Expand to Social after 2-week monitoring gate
4. Review 60-day LTV for Treatment converters at 30-day post-launch mark

---

## Assumptions and Limitations

- 30-day observation window may not capture full LTV or long-term retention effects
- Missing device_type and traffic_source for ~3% of users (filled with 'Unknown')
- Revenue outliers in Control (max $8,610) may inflate per-converted-user averages
- Social traffic segment anomaly requires further investigation
- Novelty effect cannot be ruled out without extended follow-up observation

---

## Screenshots Included

| File | Content |
|---|---|
| `screenshots/summary_metrics.png` | Control vs Treatment full metrics comparison with charts |
| `screenshots/hypothesis_test_output.png` | Z-test calculation, inputs, and decision output |
| `screenshots/kpi_tree_preview.png` | KPI tree visualization preview |
