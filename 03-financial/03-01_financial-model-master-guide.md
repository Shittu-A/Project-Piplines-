# 03-01 — Financial Model Master Guide
*Last updated: March 2026 | Part of: 03-financial series*
*Depends on: 01-02*

---

## 1. Purpose

This is the authoritative guide to the financial model workbook used across this pipeline. Every project model is built from the same architecture defined in `01-02_financial-model-architecture.md`. This guide explains the model's conventions, how to use it, how to populate it for a new project, and what outputs lenders expect.

Read this document before opening any project model. Reference it when a formula logic question arises. Update it when a modelling convention changes.

---

## 2. Model Files and Naming

Each project has one financial model file:

`[ProjectCode]_FinModel_v[X.X]_[YYYYMMDD].xlsx`

Examples:
- `P1-LFGE_FinModel_v1.0_20260315.xlsx`
- `P4-MSW-AD_FinModel_v2.3_20260901.xlsx`

Project codes:
| Code | Project |
|---|---|
| P1-LFGE | Landfill Gas to Electricity |
| P2-RNG | Landfill Gas to RNG |
| P3-TRANS | LFG to Transport Fuel |
| P4-MSW | MSW Anaerobic Digestion |
| P5-FOOD | Food Waste AD |
| P6-WWTP | WWTP Biogas |
| P7-CLSD | Closed Landfill |

---

## 3. Colour Coding and Cell Types

| Colour | Meaning | Where Used |
|---|---|---|
| Blue font, yellow fill | Hard-coded input | Input tabs only |
| Black font, white fill | Formula / calculated | Calculation and output tabs |
| Green font, light green fill | Cross-tab link | Any tab that pulls from another |
| Red font, orange fill | Override / sensitivity | SCENARIOS tab only |
| Grey fill | Label / non-input | Headers, row labels |

**Rule:** Never hard-code a number in a calculation or output tab. If you need a constant that belongs in an output tab, put it in an input tab and link to it. This rule is absolute and enforced on model review.

---

## 4. Time Dimension

- **Construction period:** Modelled quarterly (Q1, Q2, Q3, Q4 per year). Typically 2–4 years.
- **Operations period:** Modelled annually (Year 1, Year 2, ..., Year N). N = project life (typically 20 years from COD).
- **Transition:** COD (Commercial Operations Date) is Year 0 in the operations model. Year 1 is the first full year of operations.
- **Ramp-up:** If the project ramps up to full capacity over Year 1 (common for AD projects), model Year 1 at X% of full capacity as specified in the TECH input tab.

---

## 5. Key Formula Conventions

### 5.1 Revenue Formula

```
Annual Revenue (USD) =
  [Energy Revenue]
  + [Gate Fee Revenue]
  + [Carbon Credit Revenue × (1 − Haircut%)]    ← use for DSCR
  + [Carbon Credit Revenue × Haircut%]           ← tracked separately as "upside carbon"
  + [Digestate/Other Revenue]
```

Energy Revenue (USD):
```
= Net Generation (kWh) × PPA Price (USD/kWh) × (1 + Escalation)^(Year-1)
```

Gate Fee Revenue (USD):
```
= Waste Throughput (tonnes) × Gate Fee (NGN/tonne) × (1 + CPI_NG)^(Year-1) / FX(Year)
```

Carbon Credit Revenue (USD):
```
= [Credits Forward Sold × Forward Price] + [Credits Spot × Spot Price]
× Credit Generation Curve(Year)
```

### 5.2 FX Formula

```
FX(Year) = FX_Base × (1 + FX_Devaluation%)^(Year − Base_Year)
```
Where FX_Base = NGN/USD at financial close (input in MACRO tab).

### 5.3 DSCR Formula

```
CFADS(Year) = EBITDA(Year) − Tax(Year) − Maintenance CAPEX(Year) − ΔWorking Capital(Year)

DSCR(Year) = CFADS(Year) / Debt Service(Year)

Debt Service(Year) = Interest(Year) + Principal Repayment(Year)
```

DSCR is calculated annually for all years with outstanding debt. The minimum DSCR across all years is the headline metric.

### 5.4 Debt Sculpting

For sculpted repayment (where principal payments are sized to maintain a target DSCR):
```
Principal(Year) = CFADS(Year) / Target_DSCR − Interest(Year)
```
This is an iterative calculation — enable Excel iterative calculation (File → Options → Formulas → Enable Iterative Calculation, Max Iterations = 100, Max Change = 0.001).

### 5.5 Pioneer Status Tax

```
CIT(Year) = IF(Year ≤ Pioneer_Period, 0, MAX(0, Taxable_Income(Year)) × CIT_Rate)

Taxable_Income(Year) = EBITDA(Year) − Depreciation(Year) − Interest(Year)
```

Pioneer_Period = 5 (if Pioneer Status granted) or 0 (if not granted).

---

## 6. Populating a New Project Model

### Step 1: Copy the master template
- Copy `MASTER_TEMPLATE_FinModel.xlsx` and rename with the project code and date
- Do not modify the master template directly

### Step 2: Populate the MACRO tab
- Set base FX (NGN/USD at financial close estimate)
- Set FX devaluation assumption (base case: 12% per year)
- Set Nigerian CPI (base: 18% per year; adjust to current data)
- Set SOFR (current rate from Bloomberg/Reuters)
- Set DFI margin assumption (from indicative term sheet or benchmark)
- Set CIT rate (30%) and pioneer period (5 years if applicable)
- Set project life (years from COD)

### Step 3: Populate the TECH tab
- Installed capacity (kW or Nm³/hr output)
- Availability factor (%)
- Electrical efficiency (% net)
- Ramp-up schedule (% of full capacity in Year 1, 2)
- Degradation rate (% per year — typically 0.5–1% for gas engines; 0% for gas upgraders)
- Plant life (years)
- Parasitic load (% of gross output)

### Step 4: Populate the CAPEX tab
- Itemise all capital costs by category (see `03-02_capex-benchmarks.md` for benchmarks)
- Split each line into USD component and NGN component
- Apply construction-period FX to NGN items
- Include contingency (10–15% of hard costs) as a separate line
- Include development costs (feasibility, ESIA, legal, carbon PDD) — these are typically expensed not capitalised; check with tax advisor

### Step 5: Populate the OPEX tab
- Staff costs: headcount × annual salary × social charges
- Maintenance: % of hard CAPEX by equipment category (see `03-03_opex-benchmarks.md`)
- Consumables: gas cleaning chemicals, lubricants, enzyme/inoculant
- Insurance: 0.5–1.0% of total CAPEX per year
- MRV/Carbon: USD 20,000–40,000/year fixed budget
- Management fee: 3–5% of gross revenue
- Land lease: site-specific; NGN/year or USD/year
- Utilities: water, auxiliary power

### Step 6: Populate the REVENUE tab
- Energy price: from executed or indicative PPA/GSA (USD/kWh or USD/MMBtu)
- Annual energy escalation: from PPA terms
- Gate fee: from waste supply agreement (NGN/tonne)
- Annual gate fee escalation: Nigerian CPI
- Carbon price: base case, upside, downside (see CARBON tab)
- Carbon forward sale %: % of credits contracted forward vs spot

### Step 7: Link the calculation tabs
- LFG_GEN or BIOGAS_GEN outputs feed into ENERGY and GAS_OUTPUT
- ENERGY outputs feed into REVENUE_CALC
- REVENUE_CALC, OPEX_CALC, and TAX feed into CF, PL, BS
- DEBT_SCHED feeds DSCR and WATERFALL
- All outputs summarised in SUMMARY and RETURNS

### Step 8: Run scenarios
- Populate SCENARIOS tab with base, upside, downside, stress parameter sets
- Verify scenario switching works correctly (check formulas reference scenario input cells)
- Run SENSITIVITY tornado chart — verify all sensitivities calculate correctly

### Step 9: Model integrity checks
- DSCR column should show ≥ 1.3x in base case for all years with debt outstanding
- Balance sheet balances in every year (Assets = Liabilities + Equity)
- Cash balance never goes negative (if it does, model has an error or project is not viable)
- Equity IRR calculated correctly: verify with manual check using simplified cashflows

---

## 7. Standard Output Package for Lenders

When submitting the model to a DFI lender, provide these outputs:

1. **SUMMARY tab printout** — one page; all key metrics
2. **DSCR tab** — DSCR by year for entire loan life (base and downside case side by side)
3. **SCENARIOS tab** — base, downside, stress DSCR and equity IRR
4. **SENSITIVITY tornado chart** — top 8 variables
5. **Cashflow waterfall** — annual cashflow allocation (from CFADS to distributions)
6. **Debt schedule** — full draw and repayment schedule
7. **P&L summary** — EBITDA, EBIT, net income by year
8. **Carbon revenue analysis** — credit generation, price, revenue by year; haircut applied to DSCR

All outputs should be in both USD and NGN (dual currency view).

---

## 8. Independent Model Review

DFI lenders (IFC, AfDB) typically require an independent financial model review for projects above USD 20M by a recognised advisory firm. Standard process:
- Developer provides model to reviewer
- Reviewer rebuilds outputs in independent checker model
- Checker model is compared with developer model; discrepancies investigated
- Reviewer issues a report confirming model integrity and identifying any issues
- Developer corrects issues; model is accepted by lender

Allow 4–6 weeks and USD 15,000–40,000 budget for model review.

---

*Document version 1.0 — March 2026*
*Next document: 03-04_revenue-assumptions-nigeria-pricing.md*
