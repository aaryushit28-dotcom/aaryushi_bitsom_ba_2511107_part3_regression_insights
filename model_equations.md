# Model Equations & Variable Explanations
## Retail Chain Monthly Sales Regression

---

## Simple Regression Equations

### Model 1 — Footfall
```
monthly_sales = 446,411 + 35.68 × footfall
```
| Term | Value | Business Meaning |
|------|-------|-----------------|
| Intercept | 446,411 | Estimated monthly sales if footfall = 0 (theoretical baseline) |
| footfall coefficient | +35.68 | Each additional visitor per month → ₹35.68 more in monthly sales |
| R² | 0.7363 | Footfall alone explains 73.6% of monthly sales variation |

**Example:** A store with 8,000 visitors: `446,411 + 35.68 × 8,000 = ₹731,851`

---

### Model 2 — Marketing Spend
```
monthly_sales = 560,777 + 2.13 × marketing_spend
```
| Term | Value | Business Meaning |
|------|-------|-----------------|
| Intercept | 560,777 | Estimated monthly sales if marketing spend = ₹0 |
| marketing_spend coefficient | +2.13 | Each ₹1 of marketing spend → ₹2.13 more in monthly sales (2.1× ROI) |
| R² | 0.1672 | Marketing spend alone explains 16.7% of sales variation |

**Example:** A store spending ₹60,000 on marketing: `560,777 + 2.13 × 60,000 = ₹688,577`

---

### Model 3 — Inventory Availability
```
monthly_sales = 484,561 + 2,218 × inventory_availability_pct
```
| Term | Value | Business Meaning |
|------|-------|-----------------|
| Intercept | 484,561 | Theoretical baseline at 0% inventory availability |
| inventory coefficient | +2,218 | Each 1% increase in inventory availability → ₹2,218 more in monthly sales |
| R² | 0.0131 | Inventory alone explains only 1.3% of sales variation |

---

## Multiple Regression Equation (Final Model ★)

```
monthly_sales = 58,922
              + 1.19  × marketing_spend
              + 28.04 × footfall
              + 3,115 × staff_count
              + 3,162 × inventory_availability_pct
              + 13,271 × customer_rating
              + 14,475 × holiday_flag
              - 23,502 × type_High Street
              - 12,353 × type_Mall
              - 42,892 × type_Residential
              + 5,331  × region_North
              + 21,114 × region_South
              + 19,667 × region_West
```

---

## Coefficient Explanations (Multiple Regression)

### Numeric Variables

| Variable | Coefficient | P-value | Significant? | Business Meaning |
|----------|------------|---------|-------------|-----------------|
| marketing_spend | +1.19 | <0.001 | ✅ Yes | Every ₹1 extra marketing → ₹1.19 more sales. Positive ROI, but diminishing versus footfall. |
| footfall | +28.04 | <0.001 | ✅ Yes | Every extra visitor/month → ₹28 more sales. **Strongest operational lever.** |
| staff_count | +3,115 | 0.012 | ✅ Yes | Each additional staff member → ₹3,115 more monthly sales. Better service enables conversion. |
| inventory_availability_pct | +3,162 | <0.001 | ✅ Yes | Each 1% more inventory available → ₹3,162 more monthly sales. Out-of-stock = lost sales. |
| customer_rating | +13,271 | 0.005 | ✅ Yes | Each 1-star increase in rating → ₹13,271 more monthly sales. Reputation drives revenue. |
| holiday_flag | +14,475 | 0.027 | ✅ Yes | Holiday months generate ₹14,475 more sales vs non-holiday months on average. |

### Intercept
| Term | Value | Meaning |
|------|-------|---------|
| const (intercept) | +58,922 | Baseline estimated monthly sales for an **Airport store in the East region** when all numeric predictors equal zero. This is a theoretical baseline only — in practice, stores always have positive footfall, staff, and inventory. |

---

## Dummy Variable Explanations

### store_type Dummies

**Reference category: Airport stores**
(When all store-type dummies = 0, the store is an Airport store)

| Dummy Variable | Coefficient | P-value | Significant? | Meaning |
|---------------|------------|---------|-------------|---------|
| type_High Street | −23,502 | 0.011 | ✅ Yes | High Street stores earn ₹23,502 LESS per month than Airport stores, controlling for other factors |
| type_Mall | −12,353 | 0.196 | ❌ No | Mall stores appear to earn less than Airport stores, but this difference is NOT statistically significant at α=0.05 |
| type_Residential | −42,892 | <0.001 | ✅ Yes | Residential stores earn ₹42,892 LESS per month than Airport stores — the largest store-type gap |

**Why Airport as reference?**
Airport stores represent the premium retail environment (highest captive footfall, lowest price sensitivity, highest average transaction values). All other store types are measured as departures from this baseline.

**Why not include all 4 categories?**
Including all 4 store-type dummies (Airport + High Street + Mall + Residential) would create perfect multicollinearity — the "dummy variable trap." The model cannot distinguish the Airport effect from the intercept if all four are included. Dropping Airport makes its effect implicit in the intercept.

---

### region Dummies

**Reference category: East region**
(When all region dummies = 0, the store is in the East region)

| Dummy Variable | Coefficient | P-value | Significant? | Meaning |
|---------------|------------|---------|-------------|---------|
| region_North | +5,331 | 0.443 | ❌ No | North stores appear to earn slightly more than East, but NOT statistically significant |
| region_South | +21,114 | 0.003 | ✅ Yes | South stores earn ₹21,114 more per month than East region stores |
| region_West | +19,667 | 0.002 | ✅ Yes | West stores earn ₹19,667 more per month than East region stores |

**Why East as reference?**
East region contains the largest number of stores in the dataset and represents the "home" market for this retail chain. All regional differences are measured relative to East.

---

## Final Model Selected

**★ Multiple Regression Model**

### Selection Rationale
| Criterion | Simple Model 1 | Multiple Model |
|-----------|---------------|---------------|
| R² | 0.7363 | **0.8369** |
| Adj R² | 0.7355 | **0.8305** |
| Business variables covered | 1 (footfall only) | **6 numeric + 6 dummies** |
| Actionable levers | Footfall only | **Marketing, staff, inventory, rating, holiday, store type, region** |
| Suitable for strategic planning | Partial | **✅ Comprehensive** |

The multiple regression model is selected because it:
1. Explains 83.7% of monthly sales variation (vs 73.6% for the best simple model)
2. Provides leadership with insights across all controllable business variables
3. Controls for store type and regional differences — avoiding misleading comparisons
4. Enables "what-if" scenario modelling (e.g., "what happens if we increase marketing spend by ₹10,000?")

### Using the Final Model for Prediction
**Example prediction:** Airport store, East region, with footfall = 8,000, marketing = ₹60,000, staff = 18, inventory = 90%, rating = 4.2, non-holiday month:

```
monthly_sales = 58,922
              + 1.19 × 60,000    = +71,400
              + 28.04 × 8,000    = +224,320
              + 3,115 × 18       = +56,070
              + 3,162 × 90       = +284,580
              + 13,271 × 4.2    = +55,738
              + 14,475 × 0       = 0
              + all dummies = 0  (Airport, East → reference)
              ─────────────────────────────
              = ₹751,030 predicted monthly sales
```
