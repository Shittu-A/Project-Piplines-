# P2-06 — Financial Model Assumptions: LFG to RNG
*Last updated: March 2026 | Part of: 02-projects/P2-LFG-RNG*

---

## 1. Model Basis

**Reference configuration:** Olusosun Landfill; 2,000 Nm³/hr LFG input; membrane upgrading; 820 Nm³/hr RNG output; CNG virtual pipeline to NB Nigeria
**Co-location assumption:** P2 co-located with P1 LFGE at Olusosun (shared well field infrastructure; P1 provides internal electricity supply to P2)
**Currency:** USD base; some NGN OPEX
**Model period:** 15 years (2028–2042)

---

## 2. Capital Expenditure

### 2.1 CAPEX Summary

| Category | Amount (USD) |
|---|---|
| Equipment + civil (from P2-02) | 3,845,000 |
| Development costs (VCS, legal, permits) | 450,000 |
| Commissioning + pre-COD costs | 200,000 |
| Owner's engineer | 120,000 |
| Contingency (15% of equipment) | 577,000 |
| DSRA funded at financial close | 480,000 |
| **Total CAPEX** | **5,672,000** |

Round figure for modelling: **USD 5.7M**

**Note: P2 CAPEX is lower than P1 LFGE (USD 11.5M)** despite higher gas value — because P2 shares Olusosun site infrastructure with P1. Standalone P2 (dedicated well field + standalone site) would be USD 8.5–10M.

### 2.2 Capital Structure

| Component | Amount | % |
|---|---|---|
| DFI senior debt | 3,705,000 | 65% |
| Developer equity | 1,995,000 | 35% |
| **Total** | **5,700,000** | **100%** |

---

## 3. Revenue Assumptions

### 3.1 Gas Sales Revenue

| Year | RNG output (MMNm³) | Price (USD/Nm³) | Revenue (USD) |
|---|---|---|---|
| 1 | 5.5 | 0.33 | 1,815,000 |
| 2 | 5.8 | 0.33 | 1,914,000 |
| 3 | 6.1 | 0.34 | 2,074,000 |
| 5 | 6.0 | 0.35 | 2,100,000 |
| 7 | 5.2 (declining input) | 0.36 | 1,872,000 |
| 10 | 4.3 | 0.37 | 1,591,000 |
| 12 | 3.6 | 0.38 | 1,368,000 |

**Price escalation:** USD 0.01/year (nominal); approximately 2.5–3% annual nominal escalation (USD floor indexed to US CPI).

**Take-or-pay minimum (80% of Year 3 production):** 4.88 MMNm³ × USD 0.34 = **USD 1,659,200/year guaranteed**.

### 3.2 Carbon Revenue

| Year | Net tradeable credits | ERPA (50%) | Spot (50%) | Total carbon |
|---|---|---|---|---|
| 1 | 134,463 | 67,232 × USD 13 | 67,232 × USD 14 | 1,807,234 |
| 3 | 118,000 | 59,000 × USD 13 | 59,000 × USD 14 | 1,593,000 |
| 5 | 103,000 | 51,500 × USD 13 | 51,500 × USD 14 | 1,390,500 |
| 10 | 67,000 | 33,500 × USD 13 | 33,500 × USD 14 | 905,500 |

**DFI bankable carbon (50% haircut on ERPA tranche):**
- Year 3: 50% × (59,000 × USD 13) = **USD 383,500/year** bankable

### 3.3 Total Revenue Summary

| Year | Gas revenue | Carbon revenue | Total revenue | DFI bankable |
|---|---|---|---|---|
| 1 | 1,815,000 | 1,807,234 | 3,622,234 | 2,025,760 |
| 3 | 2,074,000 | 1,593,000 | 3,667,000 | 2,042,700 |
| 5 | 2,100,000 | 1,390,500 | 3,490,500 | 2,063,500 |
| 10 | 1,591,000 | 905,500 | 2,496,500 | 1,609,750 |
| 12 | 1,368,000 | 720,000 | 2,088,000 | 1,457,200 |

*DFI bankable = 80% gas ToP × USD price + 50% ERPA carbon haircut*

---

## 4. Operating Expenditure

### 4.1 Annual OPEX

| Category | Year 3 (USD) | Notes |
|---|---|---|
| O&M personnel (5 FTE: 1 engineer + 2 operators + 1 lab tech + 1 logistics) | 140,000 | P2 requires more staff than P1 due to upgrading complexity |
| Membrane module replacement (5-year life; amortised) | 56,000 | USD 280,000 for 2 modules / 5 years |
| Feed compressor maintenance | 30,000 | Annual service + major overhaul every 3 years |
| Activated carbon media replacement (siloxane) | 50,000 | 3 changes/year × USD 8,000 + labour |
| Iron sponge media replacement (H₂S) | 25,000 | 4 changes/year × USD 6,250 |
| Refrigeration chiller service | 15,000 | Annual service contract |
| CNG tube trailer lease (6 trailers) | 120,000 | USD 20,000/trailer/year |
| Gas transport and logistics (driver + fuel for trailers) | 60,000 | |
| Insurance (property + liability + product + BI) | 57,000 | 1% of CAPEX |
| Carbon MRV + VCS verification | 35,000 | |
| LAWMA land and gas royalty | 50,000 | USD 0.009/Nm³ of RNG sold |
| Administration and overheads | 25,000 | |
| **Total OPEX Year 3** | **663,000** | |

**OPEX profile:**
- Year 1: USD 610,000 (ramp-up)
- Year 3: USD 663,000 (steady state)
- Year 7+: USD 590,000 (reduced trailer fleet as output declines; membrane modules extended)
- Year 12: USD 480,000 (scaled down for declining gas)

**OPEX as % of revenue:** ~18% (Year 3); compares favourably to P1 (~20%), P4 (~24%)

### 4.2 EBITDA

| Year | Revenue | OPEX | EBITDA | EBITDA margin |
|---|---|---|---|---|
| 1 | 3,622,234 | 610,000 | 3,012,234 | 83% |
| 3 | 3,667,000 | 663,000 | 3,004,000 | 82% |
| 5 | 3,490,500 | 645,000 | 2,845,500 | 82% |
| 10 | 2,496,500 | 560,000 | 1,936,500 | 78% |
| 12 | 2,088,000 | 480,000 | 1,608,000 | 77% |

---

## 5. Debt Service and DSCR

### 5.1 Debt Terms

| Parameter | Value |
|---|---|
| Principal | USD 3,705,000 |
| Interest rate | SOFR + 375 bps (~7.50% at SOFR 3.75%) |
| Tenor | 12 years post-COD |
| Grace period | 18 months construction |
| Repayment | Sculpted semi-annual; back-loaded slightly to match declining CFADS |
| DSRA | 6 months debt service (~USD 480,000 capitalised at FC) |

**Annual debt service (flat equivalent):**
```
P = 3,705,000; r = 7.50%/12; n = 12 years
Annual DS = 3,705,000 × 0.075 × (1.075)^12 / ((1.075)^12 − 1)
          = 3,705,000 × 0.075 × 2.382 / 1.382
          = 3,705,000 × 0.1292 = USD 478,746/year
```

**Sculpted annual debt service:**
- Years 1–5: USD 560,000/year (higher; strong CFADS period)
- Years 6–9: USD 460,000/year
- Years 10–12: USD 320,000/year (lower; declining gas)

### 5.2 DSCR

| Year | Bankable CFADS | Sculpted DS | DSCR |
|---|---|---|---|
| 1 | 2,025,760 | 560,000 | **3.62x** |
| 2 | 2,033,000 | 560,000 | **3.63x** |
| 3 | 2,042,700 | 560,000 | **3.65x** |
| 5 | 2,063,500 | 460,000 | **4.49x** |
| 7 | 1,890,000 | 460,000 | **4.11x** |
| 10 | 1,609,750 | 320,000 | **5.03x** |
| 12 | 1,457,200 | 320,000 | **4.55x** |

**P2 DSCR is exceptionally strong** — the gas commodity revenue provides a much higher bankable CFADS than electricity (P1 DSCR ~1.52x base). P2 is the most financially robust project in the pipeline.

### 5.3 Stress DSCR

| Scenario | DSCR min | Passes 1.10x? |
|---|---|---|
| Gas price −25% (USD 0.25/Nm³) | 2.65x | Yes |
| Gas price − 40% + carbon −30% | 1.78x | Yes |
| Gas buyer defaults (carbon revenue only) | 0.79x | No — gas buyer default is fatal |
| P90 gas resource (-20%) | 2.90x | Yes |
| ERPA buyer defaults (gas revenue only) | 2.10x | Yes |
| All stress combined except buyer default | 1.50x | Yes |

**Key risk: Gas buyer default** (NB Nigeria payment failure) reduces DSCR below 1.0x. All mitigation concentrates on buyer creditworthiness + ToP contract + letter of credit.

---

## 6. Returns

| Metric | Value |
|---|---|
| Equity investment | USD 1,995,000 |
| Project IRR | ~25–30% |
| Equity IRR | ~32–40% |
| Equity payback | ~3–4 years |
| LLCR | ~3.5–4.0x |
| DSCR minimum | 3.62x (Year 1 with bankable CFADS calculation) |

P2 delivers **the highest financial returns in the pipeline** (alongside P7 for equity IRR on small CAPEX) due to the premium gas commodity value over electricity.

---

## 7. Tax and Incentive Assumptions

| Item | Assumption | Basis |
|---|---|---|
| Pioneer Status (5-year CIT holiday) | Applied; years 1–5 CIT = 0% | NIPC Pioneer Status application filed at FC |
| CIT years 6+ | 30% of taxable profit | CITA standard rate |
| VAT on gas sales | 7.5% VAT collected from buyer; passed through | Nigerian VAT Act; RNG is taxable supply |
| NOTAP registration | Technology transfer fees for membrane licence registered with NOTAP | Required for royalty payments to membrane vendor |
| Withholding tax (interest) | 10% WHT on interest paid to non-resident DFI | Nigeria-Netherlands DTA applies if Heineken structure; reduces effective WHT |
| Customs duty (equipment) | 0% import duty under ECOWAS CET for energy equipment | Most CNG and membrane equipment is zero-rated or 5% CET |

---

## 8. Sensitivity Summary

| Variable | Base case | Downside | IRR impact |
|---|---|---|---|
| Gas price | USD 0.33/Nm³ | USD 0.25/Nm³ (−24%) | IRR −7% |
| Carbon price | USD 13/tCO₂e | USD 9/tCO₂e (−31%) | IRR −4% |
| CH₄ recovery | 87% | 82% (−6%) | IRR −2% |
| Gas resource | P50 | P90 (−20%) | IRR −4% |
| OPEX overrun | Base | +20% | IRR −3% |
| Construction delay | +0 months | +6 months | IRR −2% |

**P2 is highly resilient** — even with combined gas price and carbon price stress (−24% and −31%), IRR remains above 20%.

---

*Document version 1.0 — March 2026*
