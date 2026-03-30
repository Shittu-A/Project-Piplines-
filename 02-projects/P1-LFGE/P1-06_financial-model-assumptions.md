# P1-06 — Financial Model Assumptions: LFGE
*Last updated: March 2026 | Part of: 02-projects/P1-LFGE*

---

## 1. Model Structure and File Reference

**Model file:** `P1-LFGE_FinancialModel_v[X].xlsx`
**Architecture:** Per `03-financial/03-01_financial-model-master-guide.md`
**Reference project:** 5 MW LFGE at Olusosun Landfill, Lagos
**Model period:** 20 years from COD (Years 1–20); construction period as pre-COD

All assumptions in this document populate the **Inputs tab** (yellow cells) of the financial model. Assumptions are separated into: Technical, Revenue, Cost, Financing, and Macro categories.

---

## 2. Technical Assumptions

### 2.1 Generation Profile

| Parameter | Year 1 | Year 2 | Year 3–10 | Year 11–20 | Notes |
|---|---|---|---|---|---|
| Installed capacity (kW) | 5,700 | 5,700 | 5,700 | 5,700 | 4 × J420 at 1,425 kW derated |
| Firm capacity for PPA (kW, N-1) | 4,275 | 4,275 | 4,275 | 4,275 | 3 × engines running |
| Plant availability (%) | 85% | 90% | 92% | 91% | Yr1 commissioning ramp; Yr11+ post-overhaul impact |
| Operating hours (hrs/year) | 7,446 | 7,884 | 8,059 | 7,972 | = 8,760 × availability |
| Net export efficiency (%) | 96% | 96% | 97% | 97% | Parasitic load ~3–4% of gross |
| Net annual generation (MWh) | 27,970 | 33,194 | 38,422 | 37,998 | |

**LFG resource decline factor:**

| Year | Resource factor | Notes |
|---|---|---|
| 1–7 | 1.00 | Resource stable / growing with new waste |
| 8–12 | 0.96 | 1%/year decline |
| 13–17 | 0.90 | 1.5%/year decline |
| 18–20 | 0.82 | Accelerating decline in older waste zones |

Resource decline does not reduce installed capacity — it reduces fuel availability, which triggers engine part-loading. Financial model applies resource factor to fuel supply, not directly to kWh (unless CH₄ drops below 35% minimum, triggering engine trip).

### 2.2 Gas Consumption

| Parameter | Value | Notes |
|---|---|---|
| LFG to engines (full load, Year 3) | 2,200 Nm³/hr | 5 MW / (52% CH₄ × 38 MJ/Nm³ × 40% efficiency) |
| CH₄ content (base case) | 52% | P50 well test assumption |
| LFG lower heating value | 20.0 MJ/Nm³ | At 52% CH₄ |
| LFG gross consumption (Year 3) | 19,285,600 Nm³/year | 2,200 × 8,766 |
| Total LFG available (Olusosun, P50) | 5,200 Nm³/hr | 40% engine utilisation of available gas |

Note: The project uses only 42% of estimated available LFG at Olusosun — significant headroom. This means: (a) gas shortage is low probability; (b) project could be expanded.

---

## 3. Revenue Assumptions

### 3.1 PPA Revenue

| Parameter | Value | Escalation |
|---|---|---|
| Capacity charge | USD 10.00/kW-month | Fixed (no escalation) |
| Firm capacity | 4,275 kW | Fixed |
| Annual capacity revenue | USD 513,000 | USD 10 × 4,275 × 12 |
| Energy charge | USD 0.087/kWh | + 2.5%/year USD CPI cap from Year 2 |
| Annual energy volume (Year 3) | 38,421,600 kWh | |
| Annual energy revenue (Year 3) | USD 3,342,679 | |
| **Total PPA revenue (Year 3)** | **USD 3,855,679** | |
| Minimum take-or-pay (85% AEG) | USD 3,177,327 | Floor revenue regardless of offtaker dispatch |

**USD to NGN conversion:**
- Invoiced in USD equivalent; paid in NGN at CBN official rate on invoice date
- FX rate: Base model NGN 1,600/USD (2026); see macro assumptions for FX path

### 3.2 Carbon Revenue

| Parameter | Base case | Conservative | Notes |
|---|---|---|---|
| Annual credits (VCS ACM0001) | 38,200 tCO₂e | 25,000 tCO₂e | Base from Section P1-05; conservative = DSCR floor |
| Contracted (Tranche A, 40%) | 10,000 tCO₂e/year | 8,000 tCO₂e/year | Fixed-price ERPA |
| Contracted price (fixed) | USD 12.00/tCO₂e | USD 10.00/tCO₂e | Year 1; no escalation |
| Spot sales (Tranche C, 30%) | 7,500 tCO₂e/year | 5,000 tCO₂e/year | Market price |
| Spot price | USD 15.00/tCO₂e | USD 10.00/tCO₂e | Year 3; +USD 0.50/year base escalation |
| Credit timing | Year 2 COD + 12 months | | First credits issued |
| **Total carbon revenue (Year 3)** | **USD 291,750** | **USD 130,000** | |

**DSCR treatment:**
- Contracted Tranche A revenue × 50% = USD 60,000 included in DSCR numerator
- Spot + floating price carbon excluded from DSCR (IFC standard)
- Financial model shows DSCR passing on electricity revenue alone (without any carbon)

### 3.3 Digestate / By-product Revenue

- P1 LFGE produces no solid by-products (gas-only input; air emissions from engine exhaust)
- Condensate from gas treatment: disposed at LAWMA site; no revenue
- Engine exhaust heat: available for CHP; no buyer identified at Olusosun in base case
  - Upside scenario: Heat offtake to adjacent food processing facility (not modelled in base)

### 3.4 Revenue Summary by Year

| Year | PPA Revenue (USD) | Carbon Revenue (USD) | Total Revenue (USD) |
|---|---|---|---|
| 1 (partial year) | 2,070,000 | 0 | 2,070,000 |
| 2 | 3,572,000 | 0 | 3,572,000 |
| 3 | 3,856,000 | 292,000 | 4,148,000 |
| 5 | 4,125,000 | 312,000 | 4,437,000 |
| 10 | 4,621,000 | 340,000 | 4,961,000 |
| 15 | 4,723,000 | 320,000 | 5,043,000 |
| 20 | 4,305,000 | 280,000 | 4,585,000 |

*Year 20 lower due to resource decline; USD escalation on energy charge partially offsets.*

---

## 4. CAPEX Assumptions

### 4.1 CAPEX Summary

| Component | USD (base) | USD (contingency +10%) | Notes |
|---|---|---|---|
| LFG collection system (well field Phase 1) | 1,200,000 | 1,320,000 | 40 wells + headers + blower |
| LFG collection system (Phase 2 expansion) | 600,000 | 660,000 | Additional 30 wells; Year 2 |
| Gas treatment skid (H₂S + siloxane + moisture) | 800,000 | 880,000 | Imported; EXW Europe + shipping |
| Engine-generator sets (4 × J420) | 4,200,000 | 4,620,000 | Clarke Energy supply + commissioning |
| Electrical balance of plant (switchgear, transformer, cable) | 750,000 | 825,000 | |
| Civil works (foundations, buildings, access road) | 1,050,000 | 1,155,000 | Julius Berger subcontract |
| SCADA / instrumentation | 250,000 | 275,000 | |
| Site infrastructure (perimeter, security, utilities) | 200,000 | 220,000 | |
| EPC management and commissioning | 400,000 | 440,000 | EPC contractor fee |
| **EPC subtotal** | **9,450,000** | **10,395,000** | |
| Development costs (permitting, EIA, PDD) | 500,000 | 500,000 | Expensed pre-COD |
| Owner's costs (legal, advisory, model audit) | 350,000 | 350,000 | |
| Insurance during construction | 100,000 | 100,000 | CAR policy |
| Financing fees (DFI upfront, advisory) | 450,000 | 450,000 | 1.5% of USD 9M DFI debt |
| DSRA pre-funding (6 months debt service) | 600,000 | 600,000 | Equity contribution to reserve |
| IDC (Interest During Construction; 18 months at 9%) | 810,000 | 810,000 | |
| **Total Project Cost** | **12,260,000** | **13,205,000** | |

**Financial model base case CAPEX: USD 11.5M** (midpoint; within USD 10–12.5M range from P1-01)

### 4.2 CAPEX Phasing (Pre-COD)

| Quarter | Spend (USD) | Cumulative (USD) | Notes |
|---|---|---|---|
| Q1 (site prep + civil) | 800,000 | 800,000 | Early civil works |
| Q2 (well field Phase 1 + civil continued) | 1,500,000 | 2,300,000 | Drilling starts |
| Q3 (equipment delivery + install) | 3,500,000 | 5,800,000 | Engines arrive |
| Q4 (electrical + commissioning) | 2,200,000 | 8,000,000 | |
| Q5 (Phase 2 wells + final commissioning) | 1,450,000 | 9,450,000 | |

EPC payment: 10% mobilisation; 80% milestone-linked; 10% retention (50% on PAC; 50% on FAC).

---

## 5. OPEX Assumptions

### 5.1 Fixed OPEX

| Item | Annual (USD) | Notes |
|---|---|---|
| Clarke Energy O&M contract | 180,000 | Full-service for 4 × J420; per engine per year |
| Gas treatment maintenance | 35,000 | Iron sponge + activated carbon media |
| Well field maintenance | 45,000 | Annual well rehabilitation + valve maintenance |
| Site staffing (see below) | 142,000 | |
| Land lease (LAWMA fee) | 25,000 | Negotiated annual GRSA fee |
| Insurance (all-risk + BI + TPL) | 95,000 | 0.85% of insured value |
| MRV costs (DOE verification + monitoring) | 55,000 | Annual verification + gas analyser calibration |
| Management fee to developer HQ | 90,000 | 3% of revenue; Year 3 |
| **Fixed OPEX subtotal** | **667,000** | |

**Site staffing:**

| Role | FTE | Monthly (NGN) | Annual (USD) |
|---|---|---|---|
| Site Manager | 1 | NGN 600,000 | USD 4,500 |
| Senior Electrical Technician | 1 | NGN 350,000 | USD 2,625 |
| Mechanical Technician | 2 | NGN 280,000 each | USD 4,200 |
| Gas/LFG Operator | 2 | NGN 250,000 each | USD 3,750 |
| Security/Logistics | 4 | NGN 100,000 each | USD 3,000 |
| **Total staffing** | **10** | | **USD 18,075/month = USD 216,900/year** |

*Convert NGN salary budget at NGN 1,600/USD; increase by NGN CPI 18%/year; cap USD equivalent at USD 3,000/month total increase.*

Full staffing budget with overheads, PAYE, pension, and training: USD 285,000/year.

### 5.2 Variable OPEX

| Item | Rate | Annual (base) |
|---|---|---|
| Lubrication oil (engine) | USD 0.0012/kWh | USD 46,000 |
| Spark plugs | USD 0.0008/kWh | USD 31,000 |
| Cooling water treatment | Lump sum | USD 12,000 |
| Diesel (site genset backup) | 50,000 litres/year | USD 50,000 |
| Utilities (site electricity self-consumption) | Lump sum | USD 8,000 |
| **Variable OPEX subtotal** | | **USD 147,000/year** |

### 5.3 Total OPEX Summary

| Category | Year 1 | Year 3 | Year 10 | Year 15 |
|---|---|---|---|---|
| Fixed OPEX | 580,000 | 667,000 | 820,000 | 950,000 |
| Variable OPEX | 125,000 | 147,000 | 175,000 | 185,000 |
| **Total OPEX** | **705,000** | **814,000** | **995,000** | **1,135,000** |

OPEX escalation: USD-denominated items (Clarke Energy contract, insurance) at 3%/year USD. NGN-denominated items (staffing, local services) at 18%/year NGN CPI, converted at contemporaneous FX rate.

### 5.4 Major Maintenance Reserve

| Event | Year | Cost (USD) | Annual provision |
|---|---|---|---|
| Engine intermediate overhaul (×4) | Year 10 | USD 400,000 | USD 40,000/year |
| Well field rehabilitation | Year 7 | USD 200,000 | USD 28,571/year |
| Gas treatment media intensive refresh | Year 5 | USD 80,000 | USD 16,000/year |
| Blower replacement (1 unit) | Year 12 | USD 60,000 | USD 5,000/year |
| **Total major maintenance provision** | | | **USD 89,571/year** |

Major maintenance reserve funded annually into a designated maintenance reserve account (offshore, USD). Lenders have first charge over reserve account.

---

## 6. Financing Assumptions

### 6.1 Capital Structure

| Tranche | Amount (USD) | % of Total | Terms |
|---|---|---|---|
| Senior DFI debt (USD) | 8,050,000 | 70% | SOFR + 3.75%; 15-year post-COD; 18-month grace |
| Equity | 3,450,000 | 30% | Developer equity + co-investor |
| **Total** | **11,500,000** | **100%** | |

### 6.2 Debt Assumptions

| Parameter | Value |
|---|---|
| Lender | IFC (primary) or AFC |
| Facility type | Term loan; project finance (non-recourse) |
| Currency | USD |
| Interest rate | SOFR (1-month) + 375 bps |
| SOFR assumption | 4.50% (2026 base; model to float) |
| All-in rate (opening) | 8.25% |
| Tenor | 15 years from COD (construction period additional) |
| Grace period (principal) | 18 months from COD (interest payable during grace) |
| Repayment profile | Sculpted (DSCR 1.30x minimum; see 03-06) |
| Upfront fee | 1.50% of facility = USD 120,750 (capitalised into IDC) |
| Commitment fee | 0.50% per annum on undrawn portion |
| DSRA requirement | 6 months projected debt service; funded at COD |
| DSRA size (initial) | USD 600,000 |

### 6.3 Equity Assumptions

| Parameter | Value |
|---|---|
| Equity invested (pre-COD) | USD 3,450,000 |
| Equity investment timing | Pro-rata with debt drawdown; equity first principle |
| Dividend lock-up | No distribution if DSCR < 1.20x in preceding 12 months |
| Equity IRR target | 18–26% (Nigerian risk premium) |
| Distribution trigger | Annual; after debt service + reserve funding |

---

## 7. Macro Assumptions

| Parameter | Base case | Stress case | Source |
|---|---|---|---|
| Nigeria CPI (NGN inflation) | 18%/year | 25%/year | CBN/IMF projection |
| USD CPI (energy charge escalation cap) | 2.5%/year | 2.5%/year | US Fed target |
| NGN/USD opening rate | NGN 1,600/USD | NGN 1,600/USD | CBN official rate, March 2026 |
| NGN annual devaluation rate | 12%/year | 18%/year | 10-year historical average |
| SOFR | 4.50% | 5.50% | Forward curve |
| Nigeria tax rate (CIT) | 30% | 30% | FIRS Act |
| Pioneer Status tax holiday | 5 years (100% CIT relief) | 3 years | Industrial Development Act |
| Education tax | 3% of assessable profit | 3% | Education Tax Act |
| WHT on dividends | 10% (resident); 7.5% (treaty) | 10% | FIRS |
| VAT on revenue | 7.5% | 7.5% | VAT Act |

**Note on Pioneer Status:** Pioneer Status for P1 LFGE is expected to be granted (waste-to-energy is a qualifying industry; see 00-02 and 01-07). Model with Pioneer Status in base case; model without as downside check — confirm DSCR ≥ 1.15x without Pioneer.

---

## 8. Key Financial Outputs Summary

| Metric | Base case | Downside (P90 resource, no carbon) |
|---|---|---|
| Total CAPEX (USD) | 11,500,000 | 11,500,000 |
| Peak debt outstanding (USD) | 8,050,000 | 8,050,000 |
| Minimum DSCR (Year 3–15) | 1.52x | 1.31x |
| Average DSCR | 1.65x | 1.42x |
| LLCR (at financial close) | 1.78x | 1.55x |
| Project IRR (unlevered, pre-tax) | 14.8% | 11.2% |
| Equity IRR (levered, post-tax) | 22.3% | 17.1% |
| Equity payback period | 5.2 years | 6.8 years |
| NPV at 12% discount rate (USD) | 4,250,000 | 2,100,000 |

**Bankability test:** Both base case and downside DSCR exceed 1.30x minimum. Project is bankable on electricity revenue alone (no carbon) in both cases. Carbon revenue is additive upside.

---

## 9. Sensitivity Summary

| Variable | ±10% change | Impact on DSCR | Impact on Equity IRR |
|---|---|---|---|
| PPA tariff | ±10% | ±0.12x DSCR | ±3.2% IRR |
| Plant availability | ±5% | ±0.09x DSCR | ±2.1% IRR |
| LFG resource | ±15% | ±0.11x DSCR | ±2.8% IRR |
| CAPEX | ±10% | ±0.08x DSCR | ±2.4% IRR |
| OPEX | ±15% | ±0.06x DSCR | ±1.8% IRR |
| Interest rate | ±100 bps | ±0.07x DSCR | ±1.5% IRR |
| Carbon price | ±50% | ±0.02x DSCR | ±0.9% IRR |

**PPA tariff and plant availability are the primary sensitivities.** LFG resource is third. Carbon price sensitivity is low because carbon is a secondary revenue stream — design intent.

---

*Document version 1.0 — March 2026*
