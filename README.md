# Part 3: Regression-Based Business Insights & Model Interpretation
## Retail Chain — Monthly Sales Driver Analysis

---

## Business Problem Summary

A retail chain leadership team wants to understand what factors drive monthly sales performance across their 80 stores. They are considering: increasing marketing spend, improving inventory availability, changing discounting strategy, reallocating staff, and prioritising certain store types or regions.

**Regression analysis is used to identify which factors are most strongly associated with monthly sales and to provide a data-supported strategic recommendation.**

---

## Dataset Description

| Field | Detail |
|-------|--------|
| File | `business_regression_data.xlsx` |
| Rows | 320 (80 stores × 4 months: Jan–Apr 2025) |
| Columns | 14 |
| Missing values | competitor_distance_km: 6 missing (filled with median); customer_rating: 8 missing (filled with median) |

### Dependent Variable
| Variable | Type | Description |
|----------|------|-------------|
| `monthly_sales` | Continuous (₹) | Total monthly revenue per store — what we are predicting |

### Independent Variables

| Variable | Type | Role | Notes |
|----------|------|------|-------|
| marketing_spend | Numeric | Predictor | Monthly marketing investment (₹) |
| footfall | Numeric | Predictor | Monthly visitor count |
| avg_discount_pct | Numeric | Tested (not in final model) | Average discount applied |
| staff_count | Numeric | Predictor | Number of staff in store |
| inventory_availability_pct | Numeric | Predictor | % of SKUs in stock |
| competitor_distance_km | Numeric | Excluded (6 missing, borderline significance) | Distance to nearest competitor |
| holiday_flag | Binary (0/1) | Predictor | 1 = holiday month |
| customer_rating | Numeric | Predictor | Average customer satisfaction score |
| store_type | Categorical | → Dummy variables | Airport / High Street / Mall / Residential |
| region | Categorical | → Dummy variables | East / North / South / West |
| store_id | Identifier | Not used | Store reference code |
| month | Date | Not used directly | Month of observation |
| monthly_profit | Numeric | Not used | Outcome correlated with target — excluded to avoid leakage |

---

## Regression Approach

### Data Preparation
1. Loaded 320 rows × 14 columns
2. Filled 6 missing `competitor_distance_km` with column median
3. Filled 8 missing `customer_rating` with column median
4. Excluded `monthly_profit` (correlated outcome), `store_id` (identifier), `month` (time identifier), and `competitor_distance_km` (borderline significance, data quality concern)
5. Created dummy variables for `store_type` and `region`

### Models Built

| Model | Type | Predictors | R² |
|-------|------|------------|-----|
| Simple Model 1 | Simple Linear Regression | footfall | 0.7363 |
| Simple Model 2 | Simple Linear Regression | marketing_spend | 0.1672 |
| Simple Model 3 | Simple Linear Regression | inventory_availability_pct | 0.0131 |
| **Multiple Model ★** | **Multiple Linear Regression** | **12 predictors** | **0.8369** |

---

## Dummy Variable Approach

### store_type
- Categories: Airport, High Street, Mall, Residential
- **Reference category: Airport** (premium retail baseline)
- Dummies created: `type_High Street`, `type_Mall`, `type_Residential`
- Coefficient interpretation: difference in monthly sales vs Airport stores, holding other variables constant

### region
- Categories: East, North, South, West
- **Reference category: East** (largest market, natural baseline)
- Dummies created: `region_North`, `region_South`, `region_West`
- Coefficient interpretation: difference in monthly sales vs East region stores

**Why drop one category?** Including all categories creates perfect multicollinearity (the "dummy variable trap"). The dropped category becomes the reference, captured by the model intercept.

---

## Model Comparison Summary

| Model | R² | Adj R² | Sig. Predictors | Verdict |
|-------|----|--------|----------------|---------|
| Simple 1 (footfall) | 0.7363 | 0.7355 | 1/1 | Strong baseline |
| Simple 2 (marketing) | 0.1672 | 0.1646 | 1/1 | Moderate |
| Simple 3 (inventory) | 0.0131 | 0.0100 | 1/1 (weak) | Very weak alone |
| **Multiple Model ★** | **0.8369** | **0.8305** | **10/12** | **★ Best — selected** |

---

## Final Model Selected

**Multiple Regression Model**

```
monthly_sales = 58,922
              + 1.19  × marketing_spend
              + 28.04 × footfall
              + 3,115 × staff_count
              + 3,162 × inventory_availability_pct
              + 13,271 × customer_rating
              + 14,475 × holiday_flag
              − 23,502 × type_High Street
              − 12,353 × type_Mall       [NOT significant, p=0.196]
              − 42,892 × type_Residential
              + 5,331  × region_North    [NOT significant, p=0.443]
              + 21,114 × region_South
              + 19,667 × region_West
```

**Why selected:** R² = 83.7%, 10 of 12 predictors significant, covers all business levers (marketing, staffing, inventory, customer experience, holiday planning, store type, region).

---

## Business Recommendation Summary

1. **Footfall is the #1 driver** — invest in everything that brings customers to stores (local events, loyalty, digital-to-physical campaigns)
2. **Inventory optimisation delivers ₹3,162 per 1% improvement** — automate replenishment, reduce stockouts
3. **Customer rating improvement: ₹13,271 per 1-star increase** — invest in service quality, not just advertising
4. **Marketing ROI is real but modest** — ₹1.19 return per ₹1 spent; do not over-index vs inventory or staffing
5. **Airport stores structurally outperform** — factor into new location strategy
6. **South & West regions outperform East** — conduct East region strategic review
7. **Discounting is NOT a significant sales driver** — reduce indiscriminate discounting

---

## Assumptions and Limitations

1. **Association, not causation:** Regression shows correlation. Controlled A/B experiments needed to prove causal impact before major reallocation decisions.
2. **4-month window only:** Jan–Apr 2025 data may not capture full seasonality (summer, festive season).
3. **Omitted variables:** Store size, product mix, local demographics, pricing not included.
4. **Multicollinearity warning:** footfall and staff_count are likely correlated — interpret jointly, not in isolation.
5. **Mild non-normality of residuals:** Prediction intervals at extremes may be less reliable.
6. **Missing values imputed with median:** 14 imputed values may introduce slight bias.

---

## Screenshots Included

| File | Shows |
|------|-------|
| `screenshots/simple_regression_output.png` | Scatter plots for Simple Models 1 & 2 with regression lines + model comparison table |
| `screenshots/multiple_regression_output.png` | Actual vs predicted, coefficient chart, dummy variable chart, model fit stats |
| `screenshots/residuals_preview.png` | Residuals vs predicted, histogram, Q-Q plot, top 5 positive & negative residuals table |
| `screenshots/model_comparison_preview.png` | R² comparison bar, F-stat comparison, full model comparison table |

---

## Repository Structure

```
part3_regression_insights/
├── data/
│   └── business_regression_data.xlsx     ← Original dataset (320 rows × 14 cols)
├── analysis/
│   ├── regression_workbook.xlsx          ← 9-sheet workbook (orig data, cleaned, dummies,
│   │                                        3 simple regressions, multiple regression,
│   │                                        residuals, model comparison)
│   ├── model_comparison.md               ← Detailed model-by-model comparison
│   └── residual_analysis.md              ← Residual diagnostics + top 10 extreme stores
├── outputs/
│   ├── regression_summary.xlsx           ← Clean comparison + residuals summary
│   ├── final_recommendation.md           ← Strategic recommendation for leadership
│   └── model_equations.md               ← All regression equations + coefficient explanations
├── screenshots/
│   ├── simple_regression_output.png      ← Simple regression visuals
│   ├── multiple_regression_output.png    ← Multiple regression visuals
│   ├── residuals_preview.png             ← Residual diagnostic plots + extreme stores
│   └── model_comparison_preview.png      ← Model comparison summary charts
└── README.md
```
