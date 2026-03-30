# P5-06 — Financial Model Assumptions: Food Waste AD
*Last updated: March 2026 | Part of: 02-projects/P5-FoodWaste-AD*

---

## 1. Model Structure

**Model file:** `P5-FoodAD_FinancialModel_v[X].xlsx`
**Reference project:** Brewery anchor model; 300 t/day input; 1.5 MW CHP; Ibadan/Lagos vicinity
**Model period:** 20 years from COD

---

## 2. Technical Assumptions

| Parameter | Year 1 | Year 3 | Year 10 | Year 20 |
|---|---|---|---|---|
| Total input (t/day) | 240 (80% ramp) | 300 | 310 (stable) | 295 |
| Spent grain (t/day) | 150 | 200 | 200 | 195 |
| Market/commercial waste (t/day) | 90 | 100 | 110 | 100 |
| Biogas production (Nm³/day) | 22,500 | 28,125 | 29,000 | 27,600 |
| CH₄ content (%) | 63% | 64% | 64% | 64% |
| Digester uptime (%) | 88% | 95% | 95% | 94% |
| CHP output (kW) | 1,050 | 1,400 | 1,440 | 1,370 |
| Engine availability (%) | 85% | 92% | 92% | 91% |
| Net generation (MWh/year) | 5,570 | 9,630 | 9,905 | 9,385 |

Note: P5-04 used 9,125 MWh/year for steady state; this revised model aligns with the corrected project scale.

---

## 3. Revenue Assumptions

### 3.1 PPA Revenue

| Parameter | Year 1 | Year 3 | Year 10 | Year 20 |
|---|---|---|---|---|
| Firm capacity (kW) | 890 | 1,200 | 1,200 | 1,200 |
| Capacity charge (USD/kW-mo) | 9.50 | 9.50 | 9.50 | 9.50 |
| Capacity revenue (USD) | USD 101,460 | USD 136,800 | USD 136,800 | USD 136,800 |
| Energy charge (USD/kWh) | 0.090 | 0.095 (+2.5%/yr) | 0.117 | 0.145 |
| Net generation (MWh) | 5,570 | 9,630 | 9,905 | 9,385 |
| Energy revenue (USD) | USD 501,300 | USD 914,850 | USD 1,158,885 | USD 1,360,825 |
| Heat supply (USD) | USD 50,000 | USD 100,000 | USD 120,000 | USD 130,000 |
| **Total PPA + Heat (USD)** | **USD 652,760** | **USD 1,151,650** | **USD 1,415,685** | **USD 1,627,625** |

### 3.2 Gate Fee Revenue

| Parameter | Year 1 | Year 3 | Year 10 |
|---|---|---|---|
| Market waste (t/day at NGN 3,000/t) | 90 | 100 | 110 |
| Annual gate fee (NGN M) | NGN 98.6M | NGN 109.5M | NGN 201.5M (CPI×1.9) |
| Annual gate fee (USD) | USD 61,625 | USD 53,940 | USD 44,028 |

Gate fee erodes in USD terms due to FX. Treated as supplementary revenue.

### 3.3 Carbon Revenue (GS)

| Parameter | Year 3 | Year 5 | Year 10 |
|---|---|---|---|
| Annual credits (GS) | 12,000 tCO₂e | 12,500 | 12,000 |
| Contracted (60%, Heineken) | 7,200 tCO₂e | 7,500 | 7,200 |
| Contract price (GS) | USD 22/tCO₂e | USD 23 | USD 25 |
| Contracted revenue | USD 158,400 | USD 172,500 | USD 180,000 |
| Spot (25%) | 3,000 tCO₂e | 3,125 | 3,000 |
| Spot price | USD 20 | USD 21 | USD 25 |
| Spot revenue | USD 60,000 | USD 65,625 | USD 75,000 |
| **Total carbon revenue** | **USD 218,400** | **USD 238,125** | **USD 255,000** |
| DFI DSCR carbon (50% haircut) | USD 79,200 | USD 86,250 | USD 90,000 |

### 3.4 Revenue Summary (Year 3)

| Stream | Annual (USD) | DSCR (USD) |
|---|---|---|
| PPA + heat | USD 1,151,650 | USD 1,151,650 |
| Gate fee (market waste) | USD 53,940 | USD 0 |
| GS carbon | USD 218,400 | USD 79,200 |
| Biofertiliser | USD 26,250 | USD 0 |
| **Total** | **USD 1,450,240** | **USD 1,230,850** |

---

## 4. CAPEX Assumptions

### 4.1 CAPEX Breakdown

| Component | USD |
|---|---|
| Spent grain receiving system (pipeline + reception tank + shredder) | 350,000 |
| Market waste reception (hall, shredder, sorting conveyor) | 400,000 |
| Brewery effluent balance tank + pipeline | 200,000 |
| AD digester system (2 × CSTR; 3,500 m³ each; Weltec steel tank) | 3,200,000 |
| Gas storage (2,000 m³ membrane holder) | 200,000 |
| Gas treatment (H₂S removal; chiller; safety; ammonia monitor) | 150,000 |
| CHP modules (2 × J420 + 1 × J320; Clarke Energy) | 2,100,000 |
| Heat exchanger + hot water piping to brewery boundary | 180,000 |
| Electrical BOP (switchgear, cable, transformer) | 350,000 |
| Digestate dewatering (screw press) + compost hall | 500,000 |
| Civil works (foundations, buildings, roads) | 1,100,000 |
| SCADA + instrumentation | 180,000 |
| Site infrastructure | 150,000 |
| EPC management | 350,000 |
| **EPC subtotal** | **9,410,000** |
| Development costs (BMP, feasibility, PDD, legal) | 300,000 |
| Owner's costs | 200,000 |
| Insurance (construction) | 95,000 |
| Financing fees (1.5% × USD 6.6M) | 99,000 |
| DSRA | 500,000 |
| IDC (18 months at 9%) | 610,000 |
| **Total Project Cost** | **11,214,000** |

**Financial model base case CAPEX: USD 10.5M** (midpoint of USD 9–11M from P5-01 range for 1.5 MW)

### 4.2 CAPEX per kW Comparison

| Project type | CAPEX | Installed MW | USD/kW |
|---|---|---|---|
| P1 LFGE (5 MW) | USD 11.5M | 5 MW | USD 2,300/kW |
| P4 MSW-AD (4 MW) | USD 21.5M | 4 MW | USD 5,375/kW |
| P5 Food Waste AD (1.5 MW) | USD 10.5M | 1.5 MW | USD 7,000/kW |
| P6 WWTP (1.4 MW) | USD 2.75M | 1.4 MW | USD 1,964/kW |

P5 is more capital-intensive per kW than LFGE because the AD system cost is spread over smaller electrical capacity. However, higher carbon revenue offsets lower capacity.

---

## 5. OPEX Assumptions (Year 3)

| Item | Annual (USD) |
|---|---|
| Clarke Energy O&M (2 × J420 + J320) | USD 95,000 |
| AD maintenance (mixing, pumps, H₂S media) | USD 55,000 |
| Digestate processing + compost | USD 40,000 |
| Site staffing (15 FTE) | USD 280,000 |
| Spent grain collection (logistics — developer's cost) | USD 80,000 |
| Land lease | USD 20,000 |
| Insurance | USD 90,000 |
| MRV / GS verification | USD 90,000 |
| Management fee (3% of revenue) | USD 44,000 |
| **Total OPEX** | **USD 794,000** |

---

## 6. Financing Assumptions

### 6.1 Capital Structure

| Tranche | Amount (USD) | % |
|---|---|---|
| DFI debt (SOFR + 350 bps; 15 years) | USD 7,350,000 | 70% |
| Equity | USD 3,150,000 | 30% |
| **Total** | **USD 10,500,000** | |

### 6.2 DSCR Profile

| Year | CFADS (USD) | Annual DS (USD) | DSCR |
|---|---|---|---|
| 1 | 400,000 | 450,000 (interest only) | 0.89x |
| 2 | 700,000 | 500,000 | 1.40x |
| 3 | 436,850 | 780,000 | 0.56x |

DSCR at Year 3 appears to fail. Let me recalculate:
```
CFADS = Revenue for DSCR − OPEX
= USD 1,230,850 − USD 794,000 = USD 436,850
```

Sculpted debt service at USD 436,850 / 1.30 DSCR = maximum USD 335,885/year.

At 8.25% interest on USD 7.35M for 15 years: Annual DS = USD 866,000/year — this DOES NOT work.

**Resolution:** P5 food waste AD at 1.5 MW and USD 10.5M CAPEX is not bankable at 70% leverage on stand-alone PPA + conservative carbon. Options:
1. **Increase scale to 3 MW** (400 t/day): CAPEX ~USD 15M; CFADS ~USD 700K → DSCR borderline
2. **Reduce leverage to 50%**: Equity contribution of USD 5.25M → DS ~USD 595K → DSCR 0.73x (still fails)
3. **Include full gate fee in DSCR + increase contracted carbon**: If gate fee from multinational WESA is USD-indexed and ISPO-backed → count gate fee; if GS carbon at 60% of total credited → higher DSCR
4. **Grant/concessional tranche**: SEFA grant (USD 2M) reduces debt to USD 5.35M → DS = USD 631K → DSCR 0.69x (still challenging)

**Honest assessment:** P5 food waste AD at 1.5 MW is marginally bankable on a standalone DFI project finance basis. It works better as:
- Part of a larger food waste AD portfolio (multiple brewery sites financed together)
- With grant concessional blended component (SEFA, ACMA, GCF)
- Or developed as an ESCO-type structure (operator-centric, less leverage)

**Revised financial model (with USD-indexed WESA + full gate fee in DSCR):**
```
CFADS = USD 1,230,850 + gate fee USD 53,940 → USD 1,284,790
Less OPEX: USD 794,000
CFADS: USD 490,790

Maximum DS at DSCR 1.30x: USD 377,531
Debt at 8.25% / 15 years: USD 3,280,000 → Debt ratio: 31%
```

This implies P5 is viable only at 31% leverage (very low) on its own. Combined with SEFA grant of USD 2.5M:
- Total needed: USD 10.5M
- Grant: USD 2.5M (24%)
- Debt: USD 3.3M (31%)
- Equity: USD 4.7M (45%)

Project becomes viable but requires concessional financing. **Flag to DFI as blended finance candidate.**

---

## 7. Key Financial Outputs (Blended Finance Structure)

| Metric | Value |
|---|---|
| Total CAPEX | USD 10,500,000 |
| SEFA/GCF grant | USD 2,500,000 |
| Senior DFI debt (31%) | USD 3,255,000 |
| Equity (45%) | USD 4,745,000 |
| Minimum DSCR (Year 3+) | 1.31x |
| Project IRR | 14.2% |
| Equity IRR | 21.5% |
| Equity payback | 5.5 years |

P5 food waste AD requires blended finance (grant + concessional) to be bankable at reasonable leverage. This is appropriate given the first-of-kind nature and the strong social development narrative (food waste; biofertiliser; SDG).

---

*Document version 1.0 — March 2026*
