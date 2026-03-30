# P4-06 — Financial Model Assumptions: MSW-AD
*Last updated: March 2026 | Part of: 02-projects/P4-MSW-AD*

---

## 1. Model Structure

**Model file:** `P4-MSWAD_FinancialModel_v[X].xlsx`
**Architecture:** Per `03-financial/03-01_financial-model-master-guide.md`
**Reference project:** 500 t/day MSW input; 3.5 MW installed electrical capacity; Agbara, Ogun State
**Model period:** 20 years from COD

---

## 2. Technical Assumptions

| Parameter | Year 1 | Year 2 | Year 3–15 | Year 16–20 |
|---|---|---|---|---|
| MSW input (t/day) | 400 (ramp) | 450 | 500 | 490 (slight decline as site matures) |
| OFMSW yield (% of MSW) | 63% | 64% | 65% | 65% |
| OFMSW to digester (t/day) | 252 | 288 | 325 | 319 |
| Digester uptime (%) | 88% | 92% | 95% | 94% |
| Biogas yield (Nm³/t OFMSW) | 90 | 95 | 100 | 98 |
| CH₄ content (%) | 58% | 59% | 60% | 60% |
| Engine availability (%) | 85% | 90% | 92% | 91% |
| Net generation (MWh/year) | 16,500 | 21,200 | 24,900 | 24,200 |

**Year 1 ramp:** Plant receives 80% of design capacity as the MBT system is commissioned and waste logistics are established. Full design capacity reached in Year 2–3.

---

## 3. Revenue Assumptions

### 3.1 Gate Fee Revenue

| Parameter | Year 1 | Year 3 | Year 10 | Year 20 |
|---|---|---|---|---|
| MSW received (t/year) | 146,000 | 182,500 | 182,500 | 178,850 |
| Average gate fee (NGN/tonne) | 6,000 | 6,000 | 9,000 (CPI ×1.5) | 16,200 (CPI escalation) |
| Gate fee revenue (NGN M) | NGN 876M | NGN 1,095M | NGN 1,643M | NGN 2,897M |
| FX rate (NGN/USD) | 1,600 | 2,030 | 4,577 | 15,000 (approx.) |
| Gate fee revenue (USD) | USD 547,500 | USD 539,409 | USD 358,978 | USD 193,133 |

**Note:** Gate fee USD value erodes significantly over time due to NGN devaluation (12%/year base case). In Year 20, gate fee contributes only USD 193K (vs. USD 547K in Year 1). This is the structural FX challenge of NGN gate fee revenue. PPA USD revenue must carry the project through the later years.

**FX sensitivity note:** At 18%/year devaluation (stress case), gate fee USD value halves by Year 7. Model must show DSCR ≥ 1.1x even without gate fee in USD terms.

### 3.2 PPA Revenue

| Parameter | Year 1 | Year 3 | Year 10 | Year 20 |
|---|---|---|---|---|
| Capacity charge (kW/month, USD) | 9.50 | 9.50 | 9.50 (fixed) | 9.50 |
| Firm capacity (kW) | 2,800 (85% of 3,300) | 3,150 | 3,150 | 3,150 |
| Capacity revenue (USD) | USD 319,200 | USD 359,100 | USD 359,100 | USD 359,100 |
| Energy charge (USD/kWh) | 0.090 | 0.095 (+2.5%/yr) | 0.117 | 0.145 |
| Net generation (MWh) | 16,500 | 24,900 | 24,900 | 24,200 |
| Energy revenue (USD) | USD 1,485,000 | USD 2,365,500 | USD 2,913,300 | USD 3,509,000 |
| **Total PPA revenue (USD)** | **USD 1,804,200** | **USD 2,724,600** | **USD 3,272,400** | **USD 3,868,100** |

PPA revenue grows in real terms due to USD CPI energy charge escalation — this partially offsets gate fee USD erosion.

### 3.3 Carbon Revenue

| Parameter | Year 3 | Year 5 | Year 10 | Notes |
|---|---|---|---|---|
| Annual credits (conservative) | 40,000 tCO₂e | 42,000 | 40,000 | After buffer pool; model uses conservative estimate |
| Contracted Tranche A (45%) | 18,000 tCO₂e | 18,900 | 18,000 | Fixed-price ERPA |
| Contract price (GS) | USD 20/tCO₂e | USD 21 | USD 22 | USD CPI escalation |
| Contracted revenue | USD 360,000 | USD 396,900 | USD 396,000 | |
| Spot (Tranche C, 25%) | 10,000 tCO₂e | 10,500 | 10,000 | Market price |
| Spot price | USD 18 | USD 19 | USD 22 | Modest escalation |
| Spot revenue | USD 180,000 | USD 199,500 | USD 220,000 | |
| **Total carbon revenue** | **USD 540,000** | **USD 596,400** | **USD 616,000** | |
| DFI bankable (50% haircut on contracted) | USD 180,000 | USD 198,450 | USD 198,000 | DSCR numerator only |

Note: Carbon revenue is more significant for P4 MSW-AD than P1 LFGE (higher credit volume; GS premium pricing). Carbon contributes ~12% of total revenue vs. ~7% for LFGE.

### 3.4 Digestate Revenue

| Parameter | Value | Notes |
|---|---|---|
| Annual compost output | 20,000 t/year | After dewatering + maturation |
| Compost price | NGN 4,000/tonne | Conservative; NGN CPI escalation |
| Annual revenue | NGN 80,000,000 = USD 50,000 | Base case |
| Conservative (DSCR) | USD 0 | Excluded from DSCR calculation |

### 3.5 Revenue Summary (Year 3 Full Operation)

| Revenue stream | Annual (USD) | % of total | For DSCR (USD) |
|---|---|---|---|
| PPA electricity | USD 2,724,600 | 55% | USD 2,724,600 |
| Gate fee (NGN at CBN rate) | USD 539,409 | 11% | USD 539,409 |
| Carbon (contracted + spot) | USD 540,000 | 11% | USD 180,000 |
| Digestate/compost | USD 50,000 | 1% | USD 0 |
| CHP heat (not in base) | USD 0 | 0% | USD 0 |
| **Total** | **USD 3,854,009** | **100%** | **USD 3,444,009** |

---

## 4. CAPEX Assumptions

### 4.1 CAPEX Summary

| Component | USD (base) | Notes |
|---|---|---|
| MBT system (reception, shredders, trommel, conveyors) | 3,500,000 | Lindner/Komptech; FOB Europe + Nigeria installation |
| AD digester system (3 × CSTR; concrete; Weltec supply) | 5,200,000 | Includes biogas holder, mixing, feed system |
| Gas treatment (H₂S removal; drying; safety systems) | 600,000 | |
| Gas engine-generators (3 × J420; Clarke Energy) | 3,150,000 | |
| Electrical BOP (switchgear, transformers, cables) | 700,000 | |
| Digestate dewatering + compost hall | 850,000 | Huber screw press + windrow infrastructure |
| Effluent lagoons (lined; 3 × 3,000 m³) | 400,000 | HDPE-lined lagoons |
| Civil and structural works (buildings, foundations, roads) | 2,800,000 | Julius Berger subcontract; local content |
| SCADA / instrumentation | 350,000 | Endress+Hauser + ABB elements |
| Site infrastructure (utilities, security, borehole) | 350,000 | |
| EPC management and commissioning | 700,000 | LSTK EPC contractor fee |
| **EPC subtotal** | **18,600,000** | |
| Development costs | 650,000 | EIA, BMP testing, PDD, feasibility |
| Owner's costs and advisory | 450,000 | |
| Insurance (construction) | 180,000 | CAR + erection all-risk |
| Financing fees | 550,000 | 1.5% × USD 13M debt |
| DSRA pre-funding | 750,000 | 6 months debt service |
| IDC (18-month construction at 9%) | 1,100,000 | |
| **Total Project Cost** | **22,280,000** | |

**Financial model base case CAPEX: USD 21.5M** (within USD 18–22M range from P4-01)

### 4.2 CAPEX Phasing

| Construction period | Spend (USD) | Cumulative |
|---|---|---|
| Q1 | 1,500,000 | 1,500,000 |
| Q2 | 3,500,000 | 5,000,000 |
| Q3 | 4,800,000 | 9,800,000 |
| Q4 | 4,200,000 | 14,000,000 |
| Q5 (commissioning period) | 3,100,000 | 17,100,000 |
| Q6 (final works + contingency) | 1,500,000 | 18,600,000 |

Total construction period: 18 months to COD.

---

## 5. OPEX Assumptions

### 5.1 OPEX Summary (Year 3, Full Operation)

| Item | Annual (USD) |
|---|---|
| Clarke Energy O&M (3 × J420) | USD 135,000 |
| MBT maintenance (conveyors, shredder wear parts) | USD 120,000 |
| AD maintenance (mixing, pumps, gas treatment media) | USD 85,000 |
| Digestate processing + composting maintenance | USD 45,000 |
| Site staffing (18 FTE; mixed grades) | USD 380,000 |
| Polymer (for digestate dewatering) | USD 45,000 |
| Land lease / site fee | USD 40,000 |
| Insurance | USD 180,000 |
| MRV / carbon verification | USD 100,000 |
| Management fee (3% of revenue) | USD 116,000 |
| Other consumables + utilities | USD 60,000 |
| **Total OPEX** | **USD 1,306,000** |

MSW-AD OPEX is substantially higher than LFGE due to mechanical complexity of MBT system and larger site staff requirements.

### 5.2 Staffing Plan

| Role | FTE | Monthly NGN salary |
|---|---|---|
| Plant Manager | 1 | NGN 700,000 |
| MBT Shift Supervisor (2 shifts) | 2 | NGN 450,000 each |
| AD Technician | 2 | NGN 350,000 each |
| Electrical Technician | 2 | NGN 320,000 each |
| Composting/Digestate Operator | 2 | NGN 250,000 each |
| Gate/Weighbridge Operator | 2 | NGN 180,000 each |
| Security (2 shifts × 4) | 4 | NGN 100,000 each |
| Admin + Finance | 2 | NGN 250,000 each |
| Driver/Logistics | 1 | NGN 150,000 |
| **Total** | **18 FTE** | |

Convert at NGN 1,600/USD and escalate at NGN CPI 18%/year. Total staffing cost Year 3: ~USD 380,000.

---

## 6. Financing Assumptions

### 6.1 Capital Structure

| Tranche | Amount (USD) | % | Terms |
|---|---|---|---|
| Senior DFI debt (USD) | 15,050,000 | 70% | SOFR + 400 bps; 15 years post-COD |
| Equity | 6,450,000 | 30% | Developer + co-investor |
| **Total** | **21,500,000** | **100%** | |

Higher equity % vs. LFGE reflects: higher technology complexity risk; gate fee NGN currency risk; first-of-kind MSW-AD in Nigeria.

Some DFI lenders may apply 65% debt / 35% equity for first MSW-AD project in Nigeria — model both scenarios.

### 6.2 Key Debt Parameters

| Parameter | Value |
|---|---|
| Interest rate | SOFR + 400 bps |
| Opening all-in rate | 8.50% |
| Tenor | 15 years post-COD |
| Grace period | 18 months from COD |
| Repayment | Sculpted (DSCR 1.30x minimum) |
| DSRA | 6 months debt service (~USD 750,000 at peak) |

---

## 7. Key Financial Outputs

| Metric | Base case | Downside (P90 yield, no carbon, FX stress) |
|---|---|---|
| Total CAPEX | USD 21,500,000 | USD 21,500,000 |
| Minimum DSCR (Year 3–15) | 1.47x | 1.18x |
| Average DSCR | 1.60x | 1.28x |
| LLCR (at financial close) | 1.72x | 1.45x |
| Project IRR (unlevered, pre-tax) | 13.5% | 9.8% |
| Equity IRR | 20.2% | 14.3% |
| Equity payback | 5.8 years | 8.2 years |

**Bankability note:** Downside case DSCR of 1.18x is above 1.10x minimum lender stress test threshold. Project is bankable with adequate risk mitigation (USD gate fee supplement; GS carbon contracted).

---

## 8. Sensitivity Summary

| Variable | ±20% change | DSCR impact | IRR impact |
|---|---|---|---|
| Gate fee (NGN) | ±20% | ±0.09x | ±1.8% |
| Biogas yield | ±20% | ±0.15x | ±2.9% |
| PPA tariff | ±10% | ±0.13x | ±2.7% |
| NGN/USD FX rate | ±30% | ±0.12x | ±2.1% |
| CAPEX | ±10% | ±0.09x | ±2.2% |
| Carbon price (GS) | ±30% | ±0.04x | ±1.1% |

Biogas yield and PPA tariff are the dominant sensitivities. FX sensitivity is elevated vs. LFGE because gate fee NGN revenue is a larger component. Carbon remains secondary.

---

*Document version 1.0 — March 2026*
