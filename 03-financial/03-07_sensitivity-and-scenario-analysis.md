# 03-07 — Sensitivity and Scenario Analysis
*Last updated: March 2026 | Part of: 03-financial series*
*Depends on: 03-06*

---

## 1. Purpose

Sensitivity and scenario analysis is not optional — it is a core lender requirement. DFIs will not approve a project without understanding how DSCR and equity IRR respond to changes in key assumptions. This document defines the standard variables, ranges, scenario definitions, and presentation formats for the pipeline.

---

## 2. Standard Sensitivity Variables

The following variables are tested in single-variable sensitivity analysis (all other variables held at base case):

| Variable | Base Case | Low (−) | High (+) | Justification |
|---|---|---|---|---|
| Energy / gas offtake price | As per contract | −20% | +20% | Price negotiation risk; contract re-opener |
| Gas generation volume (LFG/biogas) | 100% of design | −20% | +15% | Resource uncertainty; collection efficiency |
| CAPEX | 100% | +15% | −10% | Cost overrun; procurement savings |
| OPEX | 100% | +20% | −10% | Inflation; maintenance surprises |
| Carbon credit price | USD 12/tCO₂e | USD 7 (−42%) | USD 20 (+67%) | Voluntary market volatility |
| Carbon credit volume | 100% of projected | −25% | +15% | Monitoring conservatism; methodology revision |
| NGN/USD rate (annual devaluation) | 12%/year | 20%/year | 6%/year | FX risk; CBN policy |
| Availability factor | 92% | 82% | 96% | O&M performance; supply chain |
| Waste throughput (AD projects only) | 100% | −20% | +10% | Waste diversion variability |
| Gate fee (AD projects only) | Base | −25% | +15% | Contract renegotiation; market competition |

### 2.1 Tornado Chart

Present the sensitivity results as a tornado chart showing the change in minimum DSCR (base case DSCR = X.XX) for each variable at its low and high values. The longest bars represent the highest-impact variables — these are where risk mitigation should be focused.

For Nigerian waste methane projects, the typical top-3 sensitivity drivers are:
1. **Gas generation volume** (resource risk — hardest to contract away)
2. **NGN/USD devaluation** (for projects with NGN-denominated revenues)
3. **Energy / offtake price** (market/contract risk)

Carbon price sensitivity typically ranks 4th–6th — it is material but not the primary DSCR driver (consistent with treating carbon as secondary revenue).

---

## 3. Scenario Definitions

### Scenario 1 — Base Case

The central estimate. All assumptions at their most likely values. Used for: lender base case DSCR, equity IRR presentation to investors.

| Parameter | Base Case Value |
|---|---|
| Gas generation | 100% of design (P50 resource) |
| Energy / gas offtake price | Contracted price or market benchmark |
| Carbon credit price (VCS) | USD 12/tCO₂e forward; USD 12 spot (Y1) |
| Carbon DFI haircut | 50% |
| Availability | 92% |
| CAPEX | 100% of budget |
| OPEX | 100% of budget |
| NGN devaluation | 12%/year |
| CIT | 0% for pioneer period (5 years), 30% thereafter |

**Required DSCR:** ≥ 1.30x minimum across all years with debt outstanding.

---

### Scenario 2 — Upside Case

Favourable conditions across key variables. Used for: equity IRR upside presentation; Article 6 optionality illustration.

| Parameter | Upside Value |
|---|---|
| Gas generation | 115% of design (P75 resource) |
| Energy / offtake price | +10% above base (price escalation) |
| Carbon credit price | USD 20/tCO₂e (voluntary market growth) |
| Availability | 94% |
| CAPEX | −5% (procurement savings) |
| OPEX | −5% (efficiency gains) |
| NGN devaluation | 8%/year (moderate stabilisation) |
| Pioneer Status | 5 years (full period) |

---

### Scenario 3 — Downside Case

Adverse but plausible conditions. Used for: lender downside DSCR assessment; demonstrates resilience.

| Parameter | Downside Value |
|---|---|
| Gas generation | 80% of design (P25 resource) |
| Energy / offtake price | −15% below base (renegotiation or competition) |
| Carbon credit price | USD 8/tCO₂e |
| Carbon DFI haircut | 75% (more conservative lender position) |
| Availability | 87% |
| CAPEX | +10% overrun |
| OPEX | +15% above budget |
| NGN devaluation | 18%/year |
| Pioneer Status | 3 years only |
| CIT from Year 4 | 30% |

**Required DSCR:** ≥ 1.10x minimum.

---

### Scenario 4 — Stress Case

Combination of multiple adverse outcomes simultaneously. Tests project resilience under a "what if everything goes wrong" scenario. Used for: lender stress test; DSRA adequacy assessment.

| Parameter | Stress Value |
|---|---|
| Gas generation | 70% of design (P10 resource) |
| Energy / offtake price | −20% below base |
| Carbon credit price | USD 6/tCO₂e |
| Carbon excluded from DSCR | 100% excluded |
| Availability | 83% |
| CAPEX | +15% overrun (funded from equity — no additional debt) |
| OPEX | +20% above budget |
| NGN devaluation | 22%/year |
| No pioneer status | CIT 30% from Year 1 |
| Ramp-up delayed | +6 months COD delay |

**Required:** No year with DSCR < 1.0x (no technical default). DSRA drawdown acceptable if DSCR briefly falls below 1.1x in stress.

---

## 4. Breakeven Analysis

Breakeven analysis identifies the minimum value of each key variable at which the project remains viable (DSCR ≥ 1.3x in base case). Present as a table:

| Variable | Base Case Value | Breakeven Value | Headroom |
|---|---|---|---|
| Energy / gas offtake price | USD 0.10/kWh | USD 0.074/kWh | 26% below base |
| Gas generation volume | 100% | 72% of design | 28% below base |
| CAPEX | USD 10M | USD 13.5M (35% overrun) | Comfortable |
| Carbon credit price | USD 12/tCO₂e | USD 4/tCO₂e (only 50% haircut applies) | Very comfortable |
| NGN devaluation | 12%/year | 28%/year | Comfortable for realistic range |

Breakeven values give lenders and investors an intuitive sense of how much can go wrong before debt service is at risk. Present alongside the tornado chart.

---

## 5. Monte Carlo Analysis (Advanced)

For projects above USD 20M or those where lenders specifically request it, run a Monte Carlo simulation:
- Define probability distributions for top 5–6 sensitivity variables (triangular or normal distributions)
- Run 1,000+ iterations sampling from each distribution
- Plot DSCR distribution (histogram) — show P10, P50, P90 DSCR outcomes
- Report: probability that DSCR falls below 1.3x; probability below 1.1x; probability below 1.0x

This is not required for all projects — reserve for the largest and most complex. Use @RISK (Palisade) or Python/pandas for Monte Carlo.

---

## 6. Presentation Format for Lenders

Include the following in the financial model submission to lenders:
1. **Summary table:** Base, Upside, Downside, Stress — DSCR minimum and equity IRR in each scenario
2. **Tornado chart:** Top 8 sensitivity variables vs DSCR impact
3. **Breakeven table:** As above
4. **DSCR profile chart:** Base vs Downside DSCR by year (line chart)
5. **Carbon revenue haircut table:** DSCR at 100%, 75%, 50%, 25%, 0% carbon revenue credit

*Document version 1.0 — March 2026*
