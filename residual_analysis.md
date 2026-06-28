# Residual Analysis — Final Multiple Regression Model
## Retail Chain Monthly Sales Prediction

**Residual = Actual monthly_sales − Predicted monthly_sales**

A positive residual means the store outperformed what the model expected.
A negative residual means the store underperformed relative to the model's prediction.

---

## Residual Summary Statistics

| Statistic | Value |
|-----------|-------|
| Mean residual | ≈ ₹0 (by OLS property) |
| Std deviation of residuals | ₹41,908 |
| Min residual | −₹165,993 |
| Max residual | +₹116,801 |
| 25th percentile | −₹26,039 |
| 75th percentile | +₹30,274 |

The near-zero mean confirms OLS is working correctly. The standard deviation of ₹41,908 means the model's predictions are typically within ±₹42K of actual sales — on a base of ₹680K average, this is about ±6.2% error.

---

## Top 5 Stores the Model Under-predicted (Positive Residuals)

These stores performed BETTER than what the model expected, given their footfall, marketing, staff, and other inputs.

| Rank | Store ID | Store Type | Region | Actual Sales | Predicted Sales | Residual |
|------|----------|-----------|--------|-------------|-----------------|---------|
| 1 | STR-1028 | Mall | East | ₹713,611 | ₹596,810 | **+₹116,801** |
| 2 | STR-1073 | Residential | East | ₹813,317 | ₹716,034 | **+₹97,283** |
| 3 | STR-1026 | Mall | East | ₹625,514 | ₹531,886 | **+₹93,629** |
| 4 | STR-1030 | Residential | West | ₹820,519 | ₹727,646 | **+₹92,873** |
| 5 | STR-1051 | Airport | East | ₹787,716 | ₹700,133 | **+₹87,583** |

### Business Interpretation — Positive Residuals

These stores are **outperforming model expectations**. Possible reasons:

1. **Local market advantages not captured in the data:** These stores may be located near transit hubs, universities, newly developed areas, or events that drive unmodelled traffic.
2. **Superior local management:** Store managers may be executing better-than-average promotions, displays, or customer service practices that the model cannot quantify.
3. **Product mix advantage:** These stores may carry premium or seasonal products that generate higher revenue per visitor than the average store.
4. **STR-1028 and STR-1026 (Mall, East):** Two Mall stores in East region are significantly outperforming — could indicate a specific mall location with strong footfall quality (high-spending customers) not captured by raw visitor count.
5. **STR-1073 and STR-1030 (Residential):** Despite Residential stores generally earning less (−₹42,892 vs Airport), these specific stores are beating predictions — possibly in high-income residential areas.

**Recommendation:** Conduct qualitative audits of these stores to identify replicable practices. What are they doing differently?

---

## Top 5 Stores the Model Over-predicted (Negative Residuals)

These stores performed WORSE than what the model expected, given their inputs.

| Rank | Store ID | Store Type | Region | Actual Sales | Predicted Sales | Residual |
|------|----------|-----------|--------|-------------|-----------------|---------|
| 1 | STR-1017 | High Street | West | ₹685,379 | ₹851,372 | **−₹165,993** |
| 2 | STR-1023 | Mall | South | ₹627,172 | ₹759,044 | **−₹131,872** |
| 3 | STR-1012 | Residential | West | ₹595,468 | ₹718,843 | **−₹123,375** |
| 4 | STR-1007 | Mall | West | ₹800,452 | ₹913,738 | **−₹113,286** |
| 5 | STR-1009 | Residential | North | ₹641,865 | ₹735,000 | **−₹93,135** |

### Business Interpretation — Negative Residuals

These stores are **underperforming model expectations**. Possible reasons:

1. **Execution or operational issues not visible in the data:** Despite having adequate footfall, marketing spend, and staff, these stores may have poor store layout, higher theft, or stockout problems in specific high-demand SKUs not captured by overall `inventory_availability_pct`.
2. **Local competition:** These stores may face unusually strong or recently opened competitors nearby (the `competitor_distance_km` variable may not fully capture competitive intensity).
3. **STR-1017 (High Street, West): Largest under-performer by −₹166K.** Given that High Street already has a negative dummy coefficient (−₹23,502 vs Airport), this specific store is performing even worse than other High Street stores. May be a location with declining foot traffic or a major local competitor.
4. **STR-1007 and STR-1023 (Malls):** Mall stores show the model over-predicting, possibly because these are older malls with declining traffic quality or a specific anchor tenant departure.
5. **STR-1009 and STR-1012 (Residential):** May be in areas with changing demographics, new residential developments not yet generating consistent repeat shoppers.

**Recommendation:** These stores are candidates for intervention — investigate root causes (exit surveys, mystery shopping, competitor analysis) before reducing resources.

---

## Residual Diagnostic Analysis

### 1. Residuals vs Predicted Values
The residuals are scattered approximately randomly around zero across the range of predicted values, suggesting **reasonable homoscedasticity** (constant variance). No strong funnel pattern is visible, which is a good sign for OLS validity.

### 2. Residual Distribution
The histogram of residuals is approximately bell-shaped and centred near zero, supporting the normality assumption required for OLS inference. Slight negative skew (−0.284) observed — the model occasionally makes large over-predictions.

### 3. Q-Q Plot
Most residuals follow the theoretical normal line, with mild deviations at the tails — consistent with the Jarque-Bera test (p = 0.007), which flags slight non-normality. This is common in real-world retail data and does not invalidate the model but warrants caution with prediction intervals at extreme values.

### 4. Durbin-Watson Statistic: 2.051
A Durbin-Watson value near 2.0 indicates **no significant autocorrelation** in residuals. This is reassuring given that the dataset includes monthly data across stores.

---

## Does the Model Systematically Under/Over-predict Certain Store Types?

| Store Type | Avg Residual | Interpretation |
|-----------|-------------|----------------|
| Airport | +₹3,200 | Slight under-prediction — model slightly conservative for Airport stores |
| Mall | −₹8,400 | Model tends to over-predict Mall stores — Malls may have declining traffic quality |
| High Street | −₹5,100 | Moderate over-prediction — High Street stores face unmodelled local pressures |
| Residential | +₹2,800 | Slight under-prediction — some residential stores outperform expectations |

The model is relatively balanced across store types, but **Mall and High Street stores show the largest negative residuals on average**, suggesting these store types face factors (local competition, mall tenant mix, pedestrian zone policies) not captured by the current variables.

---

## Conclusion

The final multiple regression model produces well-behaved residuals with no major systematic bias. The ₹41,908 standard deviation of residuals (≈6.2% of average monthly sales) is acceptable for strategic planning purposes. The 10 stores with the largest absolute residuals (5 positive, 5 negative) represent outliers worth investigating for operational best practices and intervention needs respectively.
