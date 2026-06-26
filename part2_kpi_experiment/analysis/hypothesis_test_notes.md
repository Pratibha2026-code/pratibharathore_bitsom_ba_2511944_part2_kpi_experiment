# Hypothesis Test Notes — Campaign Experiment Analysis

## 1. Business Context

The company launched a new onboarding and activation campaign (Treatment) to improve user conversion and early engagement relative to the existing experience (Control). Leadership needs statistical evidence to decide whether to roll out the Treatment to all users.

---

## 2. Metric Selected for Hypothesis Testing

**Primary Metric: Paid Conversion Rate**

**Definition:** Proportion of users in each group who converted to a paid subscription within the 30-day observation window.

**Why this metric:**
- It is the North Star metric — directly tied to revenue generation and business growth
- It represents the ultimate outcome of the entire onboarding funnel (landing page → trial → onboarding → paid)
- Statistical testing on a binary outcome (converted: 0/1) is well-suited to a two-proportion Z-test
- Other funnel metrics (trial start, onboarding completion) are supporting; the decision gate is paid conversion

---

## 3. Hypotheses

**Null Hypothesis (H₀):**
The paid conversion rate in the Treatment group is less than or equal to the paid conversion rate in the Control group.

> H₀: p_treatment ≤ p_control

**Alternate Hypothesis (H₁):**
The paid conversion rate in the Treatment group is greater than the paid conversion rate in the Control group.

> H₁: p_treatment > p_control

---

## 4. Test Design

| Parameter | Value |
|---|---|
| Test Type | One-tailed Two-Proportion Z-Test |
| Direction | Right-tailed (Treatment > Control) |
| Significance Level (α) | 0.05 |
| Confidence Level | 95% |
| Minimum Detectable Effect | 1.5 percentage points (practical threshold) |

**Why one-tailed?**
The business question is directional: we only care if the Treatment *improves* conversion. A two-tailed test would also detect harm, but the decision to launch requires evidence of *improvement* specifically. One-tailed testing gives more power to detect a positive effect when that is the only actionable direction.

---

## 5. Test Inputs

| Input | Value |
|---|---|
| Control group size (n₁) | 693 |
| Treatment group size (n₂) | 715 |
| Control conversions | 22 |
| Treatment conversions | 50 |
| Control conversion rate (p₁) | 3.17% |
| Treatment conversion rate (p₂) | 6.99% |
| Pooled proportion (p_pool) | (22+50)/(693+715) = 0.0512 |
| Standard Error | √[p_pool×(1−p_pool)×(1/n₁+1/n₂)] = 0.01175 |

---

## 6. Test Calculation

```
Z = (p₂ − p₁) / SE
Z = (0.0699 − 0.0317) / 0.01175
Z = 0.0382 / 0.01175
Z = 3.2519
```

| Output | Value |
|---|---|
| Z-Statistic | 3.2519 |
| P-Value (one-tailed) | 0.000573 |
| Critical Z at α=0.05 | 1.645 |
| Decision | **REJECT H₀** |

---

## 7. Test Output & Interpretation

**P-value = 0.000573 < 0.05 → Statistically significant result**

The Z-statistic of 3.25 far exceeds the critical value of 1.645, placing the result well beyond the 95% confidence threshold. The probability of observing this conversion lift (or greater) purely by chance if H₀ were true is less than 0.06%.

**Decision Rule:**
- If p-value < 0.05 → Reject H₀ → Treatment has a statistically significant positive effect
- If p-value ≥ 0.05 → Fail to reject H₀ → Insufficient evidence to launch

**Conclusion: Reject H₀**

The Treatment campaign produces a statistically significant improvement in paid conversion rate — 6.99% vs 3.17% in Control, representing a **+3.82 percentage point absolute lift** and a **+120.3% relative increase**.

---

## 8. Effect Size & Practical Significance

| Measure | Value |
|---|---|
| Absolute lift | +3.82 percentage points |
| Relative lift | +120.3% |
| Cohen's h (effect size) | ~0.20 (small-to-medium effect) |

The effect is not only statistically significant but also practically meaningful. A 120% relative improvement in paid conversion would materially impact monthly recurring revenue at scale.

---

## 9. Guardrail Metric Tests

Beyond the primary test, guardrail metrics were also evaluated:

### Support Ticket Rate
- Control average: 0.2193 tickets/user
- Treatment average: 0.3720 tickets/user
- Independent samples t-test p-value: 0.000027 (**significant increase**)
- **Risk flag:** Treatment significantly raises support burden — needs monitoring post-launch

### Refund Rate
- Control: 0.0% (0 refunds)
- Treatment: 0.42% (3 refunds)
- Fisher's Exact test: not significant at α=0.05 given small counts
- **Assessment:** Marginal, but warrants tracking at scale

### Engagement Score
- Control average: 57.03
- Treatment average: 62.93
- Independent samples t-test p-value: < 0.000001 (**significant increase**)
- **Positive signal:** Higher engagement in Treatment group supports long-term retention hypothesis

### Average Days to Convert
- Control: 8.9 days
- Treatment: 6.4 days
- **Positive signal:** Treatment users convert faster, suggesting the campaign reduces friction effectively

---

## 10. Overall Hypothesis Test Verdict

The primary hypothesis test strongly supports launching the Treatment campaign. The paid conversion rate improvement is statistically significant (p=0.000573), practically large (+120% relative lift), and consistent across most segments. However, the significant increase in support ticket volume is a guardrail risk that should be managed before a full rollout.

**Recommendation based on test results:** Proceed with a phased launch while monitoring support ticket volume, refund rate, and per-converted revenue closely.
