# Model Comparison — Regression Analysis
## Retail Chain Monthly Sales Prediction

---

## Models Built

| # | Model Name | Type | Predictors |
|---|-----------|------|------------|
| 1 | Simple Model 1 | Simple Linear Regression | footfall |
| 2 | Simple Model 2 | Simple Linear Regression | marketing_spend |
| 3 | Simple Model 3 | Simple Linear Regression | inventory_availability_pct |
| 4 | **Multiple Model ★** | **Multiple Linear Regression** | **footfall + marketing_spend + staff_count + inventory_availability_pct + customer_rating + holiday_flag + 3 store_type dummies + 3 region dummies** |

---

## Model 1 — Simple Regression: footfall

**Equation:** `monthly_sales = 446,411 + 35.68 × footfall`

| Metric | Value |
|--------|-------|
| R-Squared | 0.7363 |
| Adjusted R-Squared | 0.7355 |
| F-Statistic | 887.85 |
| Prob (F) | < 0.001 |
| footfall coefficient | +35.68 |
| footfall p-value | < 0.001 |

**Significant variables:** footfall ✅

**Business usefulness:** Very high. Footfall alone explains 73.6% of variation in monthly sales. This is the single strongest predictor. Every additional visitor per month is associated with ₹35.68 more in monthly sales.

**Limitation:** Does not account for marketing investment, inventory quality, store type, or regional differences. Provides no guidance on levers other than traffic volume.

---

## Model 2 — Simple Regression: marketing_spend

**Equation:** `monthly_sales = 560,777 + 2.13 × marketing_spend`

| Metric | Value |
|--------|-------|
| R-Squared | 0.1672 |
| Adjusted R-Squared | 0.1646 |
| F-Statistic | 63.86 |
| Prob (F) | < 0.001 |
| marketing_spend coefficient | +2.13 |
| marketing_spend p-value | < 0.001 |

**Significant variables:** marketing_spend ✅

**Business usefulness:** Medium. Marketing spend is statistically significant and shows a positive ROI (each ₹1 spent → ₹2.13 in sales), but only explains 16.7% of sales variation. Many other factors matter more.

**Limitation:** Omits footfall, store characteristics, and regional effects. Cannot be used to set optimal marketing budgets without controlling for other drivers.

---

## Model 3 — Simple Regression: inventory_availability_pct

**Equation:** `monthly_sales = 484,561 + 2,218 × inventory_availability_pct`

| Metric | Value |
|--------|-------|
| R-Squared | 0.0131 |
| Adjusted R-Squared | 0.0100 |
| F-Statistic | 4.25 |
| Prob (F) | 0.041 |
| inventory coefficient | +2,218 |
| inventory p-value | 0.041 |

**Significant variables:** inventory_availability_pct ✅ (weakly)

**Business usefulness:** Low as a standalone predictor. Only 1.3% of sales variation explained. However, the direction is correct (higher availability → higher sales), and it becomes more meaningful in the multiple regression where other factors are controlled.

**Limitation:** Cannot be used alone for business decisions. The low R² means most of what drives sales is not captured here.

---

## Model 4 — Multiple Regression (Final Model ★)

**Predictors:** footfall, marketing_spend, staff_count, inventory_availability_pct, customer_rating, holiday_flag, type_High Street, type_Mall, type_Residential, region_North, region_South, region_West

| Metric | Value |
|--------|-------|
| R-Squared | **0.8369** |
| Adjusted R-Squared | **0.8305** |
| F-Statistic | 131.28 |
| Prob (F) | < 0.001 |
| Observations | 320 |
| Significant predictors | 10 of 12 |

**Significant variables (p < 0.05):**
- footfall ✅ (+28.04 per visitor)
- marketing_spend ✅ (+1.19 per ₹1 spent)
- staff_count ✅ (+3,115 per staff)
- inventory_availability_pct ✅ (+3,162 per 1%)
- customer_rating ✅ (+13,271 per 1-point rating)
- holiday_flag ✅ (+14,475 in holiday months)
- type_High Street ✅ (−23,502 vs Airport)
- type_Residential ✅ (−42,892 vs Airport)
- region_South ✅ (+21,114 vs East)
- region_West ✅ (+19,667 vs East)

**Not significant (p ≥ 0.05):**
- type_Mall ❌ (p = 0.196 — Mall vs Airport difference not statistically conclusive)
- region_North ❌ (p = 0.443 — North vs East difference not statistically conclusive)

**Business usefulness:** Very high. The model explains 83.7% of monthly sales variation. It provides actionable insights on six operational levers (footfall, marketing, staff, inventory, customer experience, holiday planning) plus store type and regional context.

**Limitations:**
1. Multicollinearity warning (condition number = 1.22e+06) — footfall and staff_count may be correlated
2. Does not include time-series effects (month-over-month trends not modelled)
3. Residual normality not perfect (Omnibus p = 0.013), suggesting mild heteroscedasticity
4. Omits variables like competitor pricing, local demographics, and product mix

---

## Comparison Table

| Model | R² | Adj R² | F-stat | Sig. Vars | Business Grade |
|-------|----|--------|--------|-----------|---------------|
| Simple 1 (footfall) | 0.7363 | 0.7355 | 887.85 | 1/1 | ⭐⭐⭐⭐ |
| Simple 2 (marketing) | 0.1672 | 0.1646 | 63.86 | 1/1 | ⭐⭐ |
| Simple 3 (inventory) | 0.0131 | 0.0100 | 4.25 | 1/1 (weak) | ⭐ |
| **Multiple Model ★** | **0.8369** | **0.8305** | **131.28** | **10/12** | **⭐⭐⭐⭐⭐** |

---

## Selected Final Model

**★ Multiple Regression Model**

**Reason:** Highest R² (83.7%), highest Adjusted R², most significant predictors across all business levers, and provides actionable guidance on marketing, staffing, inventory, store type, and regional strategy simultaneously.
