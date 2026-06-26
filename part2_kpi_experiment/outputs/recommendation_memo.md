# Recommendation Memo
## Campaign Experiment: New Onboarding & Activation

**To:** Leadership / Product & Growth Teams  
**From:** Business Analytics  
**Date:** June 2026  
**Subject:** A/B Experiment Results — New Campaign Onboarding Experience  

---

## Executive Summary

The new onboarding and activation campaign (Treatment) produced a **statistically significant 120% relative improvement** in paid conversion rate versus the existing experience (Control): 6.99% vs 3.17% (Z = 3.25, p = 0.0006). The campaign also improved engagement scores and accelerated time-to-conversion. However, it increased support ticket volume significantly, and average revenue per converted user was lower in Treatment, suggesting a mix shift toward lower-value plans. 

**Recommendation: LAUNCH with a phased rollout**, monitoring support load and per-user revenue quality.

---

## 1. Business Problem Statement

**What decision needs to be made:**  
Whether to roll out the new onboarding and activation campaign to all users, or continue with the existing experience.

**Who it impacts:**  
All new users entering the product; the Customer Success, Support, and Finance teams operationally; and Product leadership strategically.

**What metric should improve:**  
Paid conversion rate — the proportion of new users who subscribe within 30 days.

**What risks must be monitored:**  
- Support ticket volume (operational cost)
- Refund rate (quality of conversions)
- Average revenue per converted user (revenue mix)
- Segment-level declines (Social traffic showed a slight drop)

**What evidence is required before making a recommendation:**  
- Statistical significance on the primary metric (paid conversion rate) at α = 0.05
- Evaluation of at least 3 guardrail metrics for adverse effects
- Segment-level analysis to confirm broad vs. narrow applicability

---

## 2. North Star Metric

**Selected North Star: Paid Conversion Rate**

This is the proportion of new users who convert to a paid plan within 30 days of signup.

**Why this is the North Star:**
- It is the most direct measure of the campaign's revenue impact
- It captures the full funnel outcome: awareness → trial → activation → payment
- It is binary, measurable, and comparable across groups without distortion
- All supporting metrics (landing page visits, trial starts, onboarding completion) exist to *explain* conversion — they are drivers, not the destination

**Why other metrics are supporting:**
- Landing page visit rate, trial start rate, and onboarding completion rate are intermediate funnel steps that precede conversion; improving them is only meaningful if it ultimately drives paid conversion
- Average revenue per user is valuable but can be misleading if high-value outliers dominate (e.g., one $8,610 user inflates Control's per-converted average)
- Engagement score is a leading indicator of retention but is not the immediate business outcome

**Connection to business growth:**
More paid conversions = higher Monthly Recurring Revenue (MRR). Even a 3.82pp lift in conversion rate, compounded over thousands of monthly signups, represents substantial incremental revenue.

**What could go wrong if optimized blindly:**
The campaign could attract low-intent, price-sensitive users who convert quickly but churn fast or generate more support costs. Optimizing conversion in isolation without tracking refund rate, support load, and 90-day retention could produce short-term gains that harm unit economics.

---

## 3. KPI Tree Summary

```
NORTH STAR: Paid Conversion Rate
│
├── FUNNEL PROGRESSION
│   ├── Landing Page Visit Rate (Control: 63.6% | Treatment: 72.6%)
│   ├── Trial Start Rate (Control: 25.1% | Treatment: 29.1%)
│   └── Onboarding Completion Rate (Control: 15.6% | Treatment: 21.3%)
│
├── REVENUE QUALITY
│   ├── Average Revenue per User (Control: $51.75 | Treatment: $53.88)
│   ├── Average Revenue per Converted User (Control: $1,630 | Treatment: $770)
│   └── Days to Convert (Control: 8.9 days | Treatment: 6.4 days)
│
├── ENGAGEMENT
│   ├── Average Engagement Score (Control: 57.0 | Treatment: 62.9)
│   ├── Trial-to-Onboarding Conversion (Control: 62.0% | Treatment: 73.1%)
│   └── Segment Engagement by Region/Device
│
└── GUARDRAIL METRICS
    ├── Refund Rate (Control: 0.0% | Treatment: 0.42%) ⚠
    ├── Support Ticket Rate (Control: 0.22 | Treatment: 0.37) ⚠
    └── Avg Revenue per Converted User (Control: $1,630 | Treatment: $770) ⚠
```

The full KPI tree visual is available at `outputs/kpi_tree.png`.

---

## 4. Experiment Result Summary

| Metric | Control | Treatment | Lift | Status |
|---|---|---|---|---|
| Users | 693 | 715 | — | Balanced |
| Landing Page Visit Rate | 63.6% | 72.6% | +8.9pp | ✅ |
| Trial Start Rate | 25.1% | 29.1% | +3.9pp | ✅ |
| Onboarding Completion Rate | 15.6% | 21.3% | +5.7pp | ✅ |
| **Paid Conversion Rate ★** | **3.17%** | **6.99%** | **+3.82pp (+120%)** | **✅ SIGNIFICANT** |
| Avg Revenue Per User | $51.75 | $53.88 | +$2.13 | ✅ |
| Avg Revenue Per Converted User | $1,630 | $770 | −$860 | ⚠ Monitor |
| Refund Rate | 0.00% | 0.42% | +0.42pp | ⚠ Monitor |
| Support Ticket Rate | 0.219 | 0.372 | +0.153 | ⚠ Risk |
| Avg Engagement Score | 57.0 | 62.9 | +5.9 | ✅ |
| Avg Days to Convert | 8.9 | 6.4 | −2.5 days | ✅ |

---

## 5. Hypothesis Test Interpretation

**Test:** One-tailed Two-Proportion Z-Test on Paid Conversion Rate  
**H₀:** p_treatment ≤ p_control  
**H₁:** p_treatment > p_control  
**Significance Level:** α = 0.05

| Result | Value |
|---|---|
| Z-Statistic | 3.2519 |
| P-Value | 0.000573 |
| Decision | **Reject H₀** |

The Treatment campaign produces a statistically significant improvement in paid conversion rate. The probability of observing this result by chance is 0.06% — well below the 5% threshold. The result is also practically significant: a 120% relative improvement in conversion at scale would meaningfully increase MRR.

---

## 6. Guardrail Metric Analysis

### Refund Rate
- Treatment: 0.42% vs Control: 0.00%
- Absolute difference is small (3 users refunded in Treatment)
- **Risk Level: Low-Moderate.** Not statistically significant at this sample size, but should be tracked at scale to ensure conversions are durable.

### Support Ticket Rate
- Treatment: 0.372 tickets/user vs Control: 0.219 tickets/user
- T-test p-value = 0.000027 — **highly significant increase**
- **Risk Level: Moderate-High.** The new onboarding experience generates ~70% more support contacts per user. Before full launch, the support team capacity and ticket drivers must be understood. This is the most material guardrail concern.

### Average Revenue Per Converted User
- Treatment: $770 vs Control: $1,630
- **Risk Level: Moderate.** Treatment is converting more users but at lower average revenue. This may reflect a healthier, broader mix (fewer outlier high-value users driving the Control average) or a shift toward Free→Basic conversions. Revenue per user (ARPU) at the group level is similar ($53 vs $52), which partially mitigates this concern. However, LTV (lifetime value) analysis post-launch is essential.

### Engagement Score
- Treatment: 62.9 vs Control: 57.0 (significant, p < 0.001)
- **Positive signal.** Higher engagement correlates with better long-term retention — this is a positive guardrail outcome.

---

## 7. Segment-Level Insights

### By Region
| Region | Control Conv | Treatment Conv | Lift |
|---|---|---|---|
| North | 3.4% | 8.9% | **+5.5pp** ✅ |
| South | 3.3% | 7.6% | **+4.4pp** ✅ |
| East | 2.5% | 6.4% | **+3.9pp** ✅ |
| West | 3.4% | 5.0% | +1.6pp ✅ |

The campaign shows positive lift across all regions. North shows the strongest response and may be prioritized for deep engagement.

### By Device Type
| Device | Control Conv | Treatment Conv | Lift |
|---|---|---|---|
| Mobile | 2.6% | 7.3% | **+4.7pp** ✅ |
| Tablet | 1.8% | 7.1% | **+5.4pp** ✅ |
| Desktop | 4.5% | 6.5% | +2.0pp ✅ |

Mobile and Tablet users see the largest relative improvements — the new experience may be especially well-optimized for smaller screens.

### By Traffic Source
| Source | Control Conv | Treatment Conv | Lift |
|---|---|---|---|
| Referral | 2.5% | 11.0% | **+8.5pp** ✅ |
| Email | 2.7% | 7.1% | +4.4pp ✅ |
| Paid Search | 1.3% | 6.2% | +4.9pp ✅ |
| Organic | 2.0% | 6.2% | +4.2pp ✅ |
| Social | 7.7% | 6.0% | **−1.7pp** ⚠ |

**Note:** Social traffic is the one segment where Treatment underperforms Control. Social users may already have high conversion intent in the Control experience, and the new onboarding may disrupt that. This warrants targeted investigation.

---

## 8. Final Recommendation

### Decision: **LAUNCH — Phased Rollout**

The evidence strongly supports launching the new onboarding campaign. The primary metric (paid conversion rate) improved significantly. Supporting funnel metrics, engagement scores, and time-to-convert all moved in the right direction.

**Recommended Phased Approach:**
1. **Immediate:** Roll out Treatment to all traffic sources **except Social** (where performance was marginally lower). Monitor for 2 weeks.
2. **Week 2 gate:** If support ticket volume stabilizes within 20% of observed experiment levels, expand to Social traffic.
3. **30-day review:** Analyze 30-day and 60-day cohort retention and LTV for Treatment converters vs Control converters to validate revenue quality.
4. **90-day review:** Full post-launch evaluation including NPS, churn, and MRR impact.

---

## 9. Risks and Limitations

- **Support load risk:** The significant increase in support tickets (+70%) may offset the conversion gains through increased operational cost. Root cause analysis of ticket topics in the Treatment group should be a launch prerequisite.
- **Revenue quality risk:** Lower average revenue per converted user could indicate downplan conversion. LTV data beyond 30 days is needed to confirm full economic impact.
- **Social segment risk:** Treatment underperforms for Social traffic. A separate onboarding variant optimized for Social may be needed.
- **Novelty effect:** Some of the conversion lift may be due to user novelty with the new experience rather than durable behavioral change. Extended observation is recommended.
- **Short observation window:** 30-day revenue data may not fully capture long-term subscription retention or upgrade behavior.
- **Missing data:** 18 users had no device type, 24 had no traffic source. These were flagged and filled with 'Unknown'; this is unlikely to bias results materially.

---

## 10. Next Steps

| Priority | Action | Owner | Timeline |
|---|---|---|---|
| 1 | Investigate support ticket root causes in Treatment group | Support Ops | Pre-launch |
| 2 | Phased launch excluding Social traffic | Engineering/Product | Week 1 |
| 3 | Monitor refund rate weekly for first 60 days | Finance | Ongoing |
| 4 | Track 60-day and 90-day LTV for Treatment cohort | Analytics | 30-day post-launch |
| 5 | Design Social-specific onboarding variant | Product | Sprint 2 |
| 6 | Set up real-time dashboard for guardrail metrics | Data Engineering | Pre-launch |
