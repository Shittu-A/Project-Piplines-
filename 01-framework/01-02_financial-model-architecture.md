# 01-02 — Financial Model Architecture
*Last updated: March 2026 | Part of: 01-framework series*
*Depends on: 01-01*

---

## 1. Purpose

This document specifies the architecture and structure of the financial model to be built for each project in this pipeline. It is the specification document — a financial modeller builds from this. All 7 project models share the same architecture; only the input assumptions differ by project type (see each `Px-06` document for project-specific inputs).

The financial model serves three distinct audiences:
1. **Developer:** To understand project economics, optimise capital structure, and guide decision-making
2. **Lenders (DFIs):** To assess debt serviceability, stress-test cashflows, and determine debt quantum
3. **Equity investors:** To evaluate returns and compare against other investment opportunities

The model must be transparent, auditable, and stress-testable. DFI lenders will request the model in full and their team (or an independent model reviewer) will audit every formula.

---

## 2. Model Standards and Governance

### 2.1 Format and Tools
- **Platform:** Microsoft Excel (preferred by DFI lenders; avoids black-box concerns)
- **Version control:** File naming convention: `[ProjectCode]_FinModel_v[X.X]_[YYYYMMDD].xlsx`
- **Single workbook:** All tabs in one file — no linked external workbooks
- **No circular references:** Hard limit; use iterative calculation for debt sculpting only if necessary with clear documentation
- **Hard-coded inputs only in input tabs:** No hard-coded numbers in calculation or output tabs
- **Colour coding convention:**
  - Blue font: hard-coded inputs
  - Black font: calculated cells (formulas)
  - Green font: linked from another tab
  - Red font: override / sensitivity inputs

### 2.2 Audit Trail
- All assumptions sourced and cited (market data, technical reports, lender requirements)
- Version log tab documenting changes between versions
- Sensitivity flags clearly marked
- No hidden tabs; no password protection for lender submission version

---

## 3. Tab Structure

The model is organised into five zones: **Inputs → Calculations → Outputs → Debt → Scenarios**

### Zone 1 — INPUTS

| Tab | Contents |
|---|---|
| **MACRO** | Global macro assumptions: FX (NGN/USD baseline and annual devaluation), Nigerian CPI, US CPI, SOFR rate, corporate tax rate (30% standard / 0% pioneer period), WHT rate, VAT treatment, discount rate. |
| **TECH** | Technical parameters: installed capacity (kW or Nm³/hr), availability factor (%), net electrical efficiency (%), gas flow rates, gas composition, plant life (years), degradation curve (output decline over time), parasitic load (%). |
| **CAPEX** | Capital expenditure by component (civil, mechanical, electrical, gas collection, grid connection, development costs, financing costs, contingency). Phased by construction quarter. Currency split (USD vs NGN for each line). |
| **OPEX** | Operating expenditure: staffing (headcount × salary by grade), maintenance (% of CAPEX by equipment category), consumables (gas cleaning chemicals, oil, lubricants), insurance (% of CAPEX), MRV/carbon (annual budget), management fee (% of revenue), land lease (annual), utilities (water, auxiliary power). All items — annual, with escalation assumption. |
| **REVENUE** | Revenue inputs by stream: energy price (NGN/kWh or USD/MMBtu), annual escalation, volume (kWh/year or Nm³/year derived from TECH tab), gate fee (NGN/tonne), carbon credit volume (tCO₂e/year from carbon tab), carbon price (USD/tCO₂e), percentage sold forward vs spot, digestate price (where applicable). |
| **CARBON** | Carbon-specific inputs: methodology, additionality flag, credit generation curve by year (accounts for declining LFG resource or ramp-up), VER vs GS standard, forward sale % and forward sale price, lender haircut % applied to carbon for DSCR, co-benefit premium (if GS/CCB). |
| **FINANCE** | Financing structure: total project cost (auto-calculated from CAPEX), debt/equity split (%), debt amount (USD), equity amount (USD), loan tenor (years), grace period (years), interest rate (SOFR + margin; fixed or floating), upfront fee (%), commitment fee (%), DSRA requirement (months of debt service), construction drawdown schedule, repayment profile (annuity, sculpted, or equal principal). |

---

### Zone 2 — CALCULATIONS

| Tab | Contents |
|---|---|
| **LFG_GEN** | Landfill gas generation model (for P1, P2, P3, P7): LandGEM parameters (waste-in-place by year, DOC, decay rate k), LFG generation curve (Nm³/year), methane content curve, collection efficiency curve, delivered gas to project. |
| **BIOGAS_GEN** | Biogas generation model (for P4, P5, P6): feedstock input (tonnes/year), VS content, BMP, conversion efficiency, biogas yield curve (Nm³/year), CH₄ concentration, net biogas to engine/upgrader. |
| **ENERGY** | Energy output calculations: gross generation (kWh/year) from gas input × efficiency × availability; parasitic load deduction; net export to offtaker; heat output (kWh thermal) for CHP projects. |
| **GAS_OUTPUT** | For P2/P3: biomethane output (Nm³/year) from raw biogas × upgrading recovery rate; CO₂ reject volume; CBG/LBG mass output (kg/year). |
| **REVENUE_CALC** | Revenue by stream, by year: energy revenue (volume × price × escalation), gate fee revenue (tonnes × fee × escalation), carbon revenue (credits × price — with forward/spot split), digestate revenue, heat revenue. Total revenue by year. |
| **OPEX_CALC** | Operating costs by year: each opex line × escalation factor. Total opex by year. EBITDA = Revenue − Opex. |
| **WORKING_CAP** | Working capital: receivables cycle (days), payables cycle (days), cash requirement. Working capital movements in cashflow. |
| **TAX** | Corporate income tax calculation: taxable income (EBITDA − depreciation − interest), CIT rate (0% in pioneer period, 30% thereafter), deferred tax, WHT on distributions. |
| **DEPRECIATION** | Depreciation schedule: straight-line depreciation of CAPEX over asset life; capital allowances for tax (initial allowance 50% Y1 + 25% annual). |

---

### Zone 3 — OUTPUTS

| Tab | Contents |
|---|---|
| **PL** | Profit and Loss statement: Revenue, OPEX, EBITDA, Depreciation, EBIT, Interest, EBT, Tax, Net Income — annual for project life (typically 20–25 years). |
| **BS** | Balance Sheet: Fixed assets (net), working capital, cash, debt, equity — annual. |
| **CF** | Cashflow Statement: Operating cashflow, investing cashflow (CAPEX during construction), financing cashflow (debt drawdown, debt service, equity injections, distributions). Free cashflow. |
| **RETURNS** | Investor returns: Project IRR (unlevered), Equity IRR (levered), NPV at discount rate (equity IRR threshold), payback period, cash yield by year. |
| **SUMMARY** | One-page summary dashboard: key metrics (total project cost, debt, equity, peak DSCR, min DSCR, project IRR, equity IRR, first year revenue by stream, total carbon credits over project life). |

---

### Zone 4 — DEBT

| Tab | Contents |
|---|---|
| **DEBT_SCHED** | Debt schedule: opening balance, drawdown (by construction quarter), interest accrual, principal repayment, closing balance — quarterly during construction, annual during operations. |
| **DSCR** | Debt service coverage ratio: CFADS (Cashflow Available for Debt Service = EBITDA − tax − maintenance CAPEX − working capital change) ÷ debt service (principal + interest). Annual DSCR for entire loan life. Min DSCR. Average DSCR. |
| **LLCR** | Loan Life Coverage Ratio: NPV of CFADS over remaining loan life ÷ outstanding debt balance — calculated at each year-end. |
| **DSRA** | Debt Service Reserve Account: opening balance, top-up, drawdown, closing balance. Minimum balance = 6 months debt service. |
| **WATERFALL** | Cash waterfall: post-tax operating cashflow → operating cost payment → debt service payment → DSRA top-up → maintenance reserve → distributions to equity. |

---

### Zone 5 — SCENARIOS

| Tab | Contents |
|---|---|
| **SCENARIOS** | Base, Upside, Downside, Stress scenario definitions. For each scenario: key variable changes vs base. DSCR, equity IRR, and NPV outputs for each scenario. |
| **SENSITIVITY** | Single-variable sensitivity: tornado chart showing DSCR and equity IRR sensitivity to ±10%/±20% changes in: energy price, gas generation rate, capex, carbon price, NGN/USD rate, availability factor, opex. |
| **BREAKEVEN** | Breakeven analysis: minimum energy price for DSCR 1.3x; minimum carbon price for DSCR 1.3x (with energy at base); minimum gas volume for DSCR 1.3x. |
| **CARBON_HAIRCUT** | Carbon revenue haircut analysis: DSCR at 100%, 75%, 50%, 25%, 0% of carbon revenue — shows how robust the project is to carbon revenue underperformance. |

---

## 4. Multi-Currency Handling

Nigerian waste methane projects have a mixed currency structure that must be handled carefully in the financial model:

| Revenue/Cost Item | Currency | Model Treatment |
|---|---|---|
| PPA revenue | NGN (indexed to USD) | Convert to USD at base FX; apply FX assumption annually |
| Gate fee revenue | NGN | Convert to USD at base FX; apply FX and CPI escalation |
| Carbon credit revenue | USD | Model directly in USD |
| Equipment CAPEX | USD (imported) | Model in USD |
| Civil works CAPEX | NGN | Convert to USD at construction-period FX |
| O&M staff costs | NGN | Convert to USD at operational-period FX |
| Equipment maintenance | USD/NGN split | Model each component in appropriate currency |
| Debt service | USD (DFI loan) | Model in USD |
| InfraCredit bond (if applicable) | NGN | Model separately; convert to USD equivalent for consolidated view |

**FX Assumption:**
- Base case: NGN/USD annual devaluation of 10–15% per year (reflecting structural pressure on NGN; base case should be conservative)
- Downside: 20–25% annual devaluation
- Note: USD-indexed PPA pricing provides natural FX protection on the revenue side; the risk is concentrated in NGN-fixed costs becoming relatively more affordable (which is favourable) and in NGN distribution to local equity holders losing USD value

---

## 5. Scenario Definitions

### Base Case
The central estimate. Uses P50 resource assumptions (gas generation at median expected level), contracted offtake pricing, carbon credits at USD 12/tCO₂e (VCS) with 50% haircut applied for DSCR, NGN devaluation at 12% per year, availability 92%, full pioneer period (5 years CIT = 0%).

### Upside Case
P75 gas generation, carbon at USD 18/tCO₂e, availability 94%, full pioneer period, USD-indexed PPA escalation at 3% per year.

### Downside Case
P25 gas generation (15% below base), carbon at USD 8/tCO₂e, availability 88%, no pioneer period (CIT at full 30% from year 1), NGN devaluation 18% per year.

### Stress Case
P10 gas generation (30% below base), carbon at USD 6/tCO₂e (fully excluded from DSCR), availability 85%, no pioneer period, OPEX 20% above base, CAPEX 15% above base.

**Target:** Base case DSCR ≥ 1.3x | Downside DSCR ≥ 1.1x | Stress case DSCR > 1.0x (no default)

---

## 6. Key Financial Metrics — Definitions for Consistency

| Metric | Definition | Formula |
|---|---|---|
| EBITDA | Earnings before interest, tax, depreciation and amortisation | Revenue − Operating Costs (excl. depreciation, interest, tax) |
| CFADS | Cashflow Available for Debt Service | EBITDA − Tax − Maintenance CAPEX − Working Capital Change |
| DSCR | Debt Service Coverage Ratio | CFADS ÷ (Principal Repayment + Interest) |
| LLCR | Loan Life Coverage Ratio | NPV(CFADS over remaining loan life) ÷ Outstanding Debt |
| Project IRR | Unlevered internal rate of return | IRR of (−CAPEX, EBITDA − Tax − Maintenance CAPEX) |
| Equity IRR | Levered internal rate of return | IRR of (−Equity Investment, Distributions to Equity) |
| Payback Period | Time to recover equity investment | Year when cumulative equity distributions = equity invested |
| NPV | Net Present Value | NPV of equity cashflows at equity hurdle rate |

---

## 7. DFI Model Submission Requirements

When submitting the model to DFI lenders, ensure:
- Unprotected Excel workbook (no passwords)
- All tabs visible (no hidden tabs)
- Clear colour coding legend in a NOTES tab
- Version log updated
- Assumption sources documented in a SOURCES tab
- Independent model review by a recognised financial modelling firm (preferred by IFC and AfDB for projects > USD 20M) — engage a Big 4 advisory firm or specialist project finance modeller

---

*Document version 1.0 — March 2026*
*Next document: 01-04_feedstock-contracting-guide.md*
