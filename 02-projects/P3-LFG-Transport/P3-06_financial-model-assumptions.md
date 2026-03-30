# P3-06 — Financial Model Assumptions: LFG to Transport Fuel
*Last updated: March 2026 | Part of: 02-projects/P3-LFG-Transport*

---

## 1. Model Basis

**Reference configuration:** Olusosun Landfill; 1,500 Nm³/hr LFG input; membrane upgrading; 615 Nm³/hr RNG; CNG dispensing station + tube trailer loading
**Anchor offtake:** LAMATA VCA (4,000 kg/day minimum) + InfraCredit guarantee
**Currency:** USD base
**Model period:** 15 years (2028–2042)

---

## 2. Capital Expenditure

| Category | Amount (USD) |
|---|---|
| Equipment + civil (from P3-02) | 3,771,250 |
| Development + permits + commissioning | 480,000 |
| Contingency (12%) | 452,550 |
| Fleet conversion subsidy programme | 31,250 |
| DSRA funded at FC | 320,000 |
| **Total CAPEX** | **5,055,050** |

Round figure: **USD 5.0M**

**Capital structure:**

| Component | Amount | % |
|---|---|---|
| DFI senior debt | 3,000,000 | 60% |
| Developer equity | 2,000,000 | 40% |
| **Total** | **5,000,000** | **100%** |

**Note: 60% leverage (lower than P1 at 70%)** — DFI applies higher equity requirement for P3 because:
- First CNG dispensing project in Nigeria (technology risk premium)
- Retail revenue component (non-contracted) is a higher proportion than P1
- Fleet conversion timeline uncertainty creates ramp-up risk

---

## 3. Revenue Assumptions

### 3.1 CNG Fuel Sales Revenue

**Daily production and revenue model:**

| Year | Daily CNG (kg) | Blended price (USD/kg) | Daily revenue | Annual revenue |
|---|---|---|---|---|
| 1 (ramp) | 4,200 (76% utilisation) | 0.38 | 1,596 | 582,540 |
| 2 | 5,525 (100%) | 0.39 | 2,155 | 786,575 |
| 3 | 5,525 | 0.40 | 2,210 | 807,208 |
| 5 | 5,200 (declining gas) | 0.41 | 2,132 | 778,180 |
| 7 | 4,550 | 0.42 | 1,911 | 697,515 |
| 10 | 3,500 | 0.43 | 1,505 | 549,325 |
| 12 | 2,800 | 0.44 | 1,232 | 449,680 |

**Take-or-pay minimum (LAMATA VCA; 4,000 kg/day × USD 0.35 floor):**
- Guaranteed minimum: 4,000 × USD 0.35 × 365 = **USD 511,000/year**
- This is the DFI bankable gas revenue component

### 3.2 Carbon Revenue

| Year | Net tradeable credits | ERPA (40% × USD 12.50) | Spot (60% × USD 13.50) | Total carbon |
|---|---|---|---|---|
| 1 | 101,022 | 505,110 | 818,279 | 1,323,389 |
| 3 | 88,900 | 444,500 | 719,490 | 1,163,990 |
| 5 | 77,700 | 388,500 | 628,470 | 1,016,970 |
| 10 | 51,200 | 256,000 | 414,720 | 670,720 |
| 12 | 40,100 | 200,500 | 324,810 | 525,310 |

**DFI bankable carbon (50% haircut on ERPA):** 50% × USD 505,110 = **USD 252,555/year** (Year 1)

### 3.3 Total Revenue and DFI Bankable CFADS

| Year | Gas revenue | Carbon revenue | Total | DFI bankable CFADS |
|---|---|---|---|---|
| 1 | 582,540 | 1,323,389 | 1,905,929 | 763,555 |
| 2 | 786,575 | 1,243,000 | 2,029,575 | 861,800 |
| 3 | 807,208 | 1,163,990 | 1,971,198 | 863,555 |
| 5 | 778,180 | 1,016,970 | 1,795,150 | 830,885 |
| 10 | 549,325 | 670,720 | 1,220,045 | 664,000 |
| 12 | 449,680 | 525,310 | 974,990 | 611,255 |

*DFI bankable = 80% × LAMATA ToP + 80% × Dangote revenue + 50% × ERPA carbon*

---

## 4. Operating Expenditure

### 4.1 Annual OPEX

| Category | Year 3 (USD) | Notes |
|---|---|---|
| O&M personnel (6 FTE: engineer + 2 operators + 2 station attendants + logistics) | 160,000 | CNG station requires 24hr attendant coverage |
| Membrane + upgrading maintenance | 70,000 | Module replacement amortised; compressor service |
| H₂S media + siloxane carbon | 55,000 | Media replacement (same as P2-06 scaled) |
| CNG compressor maintenance | 35,000 | Annual service + 3-year major overhaul amortised |
| Dispenser maintenance + calibration | 20,000 | Annual SON recalibration + dispenser service |
| Security (24hr guard service) | 36,000 | Essential for CNG station cash/card handling |
| Insurance | 50,000 | 1% of CAPEX + CNG product liability |
| Carbon MRV + VCS verification | 30,000 | Annual verification cycle |
| LAWMA land rent + gas royalty | 45,000 | Royalty ~5% of CNG revenue |
| Tube trailer logistics (if used) | 20,000 | Trailer rental when off-site delivery needed |
| General and administrative | 20,000 | |
| **Total OPEX Year 3** | **541,000** | |

**OPEX profile:**
- Year 1: USD 490,000
- Year 3: USD 541,000 (steady state)
- Year 7+: USD 480,000 (reduced as throughput declines)
- Year 12: USD 380,000

### 4.2 EBITDA

| Year | Revenue | OPEX | EBITDA |
|---|---|---|---|
| 1 | 1,905,929 | 490,000 | 1,415,929 |
| 3 | 1,971,198 | 541,000 | 1,430,198 |
| 5 | 1,795,150 | 520,000 | 1,275,150 |
| 10 | 1,220,045 | 450,000 | 770,045 |
| 12 | 974,990 | 380,000 | 594,990 |

---

## 5. Debt Service and DSCR

### 5.1 Debt Terms

| Parameter | Value |
|---|---|
| Principal | USD 3,000,000 |
| Interest rate | SOFR + 400 bps (~7.75%; higher spread for CNG retail technology risk) |
| Tenor | 12 years |
| Grace period | 18 months |
| Repayment | Sculpted; front-loaded (stronger early CFADS) |
| DSRA | 6 months (~USD 320,000) |

**Annual debt service (flat equivalent):**
```
P = 3,000,000; r = 7.75%; n = 12 years
Annual DS = 3,000,000 × 0.0775 × (1.0775)^12 / ((1.0775)^12 − 1)
          = 3,000,000 × 0.1299 = USD 389,700/year
```

**Sculpted repayment:**
- Years 1–4: USD 460,000/year (front-loaded)
- Years 5–8: USD 380,000/year
- Years 9–12: USD 280,000/year

### 5.2 DSCR

| Year | Bankable CFADS | Sculpted DS | DSCR |
|---|---|---|---|
| 1 | 763,555 | 460,000 | **1.66x** |
| 2 | 861,800 | 460,000 | **1.87x** |
| 3 | 863,555 | 460,000 | **1.88x** |
| 5 | 830,885 | 380,000 | **2.19x** |
| 8 | 730,000 | 380,000 | **1.92x** |
| 10 | 664,000 | 280,000 | **2.37x** |
| 12 | 611,255 | 280,000 | **2.18x** |

**Minimum DSCR: 1.66x (Year 1)** — comfortably above 1.30x DFI minimum.

### 5.3 Stress DSCR

| Scenario | DSCR Year 3 | Passes 1.10x? |
|---|---|---|
| LAMATA VCA 6-month payment delay (DSRA absorbs) | 1.60x | Yes (DSRA covers gap) |
| Carbon price −30% (USD 9/tCO₂e) | 1.55x | Yes |
| Fleet ramp delayed (Year 1 at 50% utilisation) | 1.30x (borderline) | Yes (just) |
| Gas resource −20% (P90) | 1.72x | Yes |
| All stress combined (excluding default) | 1.18x | Yes |

**Year 1 ramp-up is the most sensitive period.** Fleet conversion timing determines Year 1 utilisation. Mitigation: Pre-sign LAMATA VCA with minimum 4,000 kg/day before FC; LAMATA BRT buses are already CNG-capable and simply need fuel supply confirmed.

---

## 6. Returns

| Metric | Value |
|---|---|
| Equity investment | USD 2,000,000 |
| Project IRR | ~22–26% |
| Equity IRR | ~28–35% |
| Equity payback | ~4–5 years |
| DSCR minimum | 1.66x (Year 1) |
| LLCR | ~2.1x |

---

## 7. Scenario: Kano P3 Financial Model

P3 at Kano Wudil (first-mover CNG market):

| Metric | Lagos Olusosun | Kano Wudil |
|---|---|---|
| CAPEX | USD 5.0M | USD 4.5M (smaller well field; no P1/P2 shared infra) |
| LFG input | 1,500 Nm³/hr | 1,000 Nm³/hr |
| Daily CNG | 5,525 kg | 3,680 kg |
| CNG price | USD 0.39/kg (competitive market) | USD 0.42/kg (first-mover premium; no competition) |
| Annual CNG revenue | USD 807,208 | USD 564,372 |
| Carbon revenue | USD 1,163,990 | USD 775,000 |
| OPEX | USD 541,000 | USD 460,000 |
| DSCR min | 1.66x | 1.55x |
| Equity IRR | 28–35% | 25–32% |

**Kano is slightly less financially attractive** than Lagos (smaller scale; lower absolute revenue) but has first-mover pricing advantage and negligible competition. Both are viable.

---

*Document version 1.0 — March 2026*
