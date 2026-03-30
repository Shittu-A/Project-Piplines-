# P7-05 — Financial Model Assumptions: Closed Landfill
*Last updated: March 2026 | Part of: 02-projects/P7-ClosedLandfill*

---

## 1. Model Basis and Scope

**Reference configuration:** Solous 1+2 combined; flare-primary; 500 kW CHP Phase 1 (Years 1–8 only)
**Carbon methodology:** VCS AMS-III.G; ERPA contracted at P90 step-down volumes
**Model period:** 15 years (Year 1 = COD 2028 through Year 15 = 2042)
**Currency:** USD base; NGN secondary (gate fee not applicable for P7)

P7 financial model is **structurally different** from all other project types in the pipeline:
- Carbon revenue is primary (≥ 65% of total CFADS); electricity is secondary and declining
- No gate fee component (gas only; no waste processing)
- Debt tenor limited to 10–12 years (resource decline makes 15-year debt unsafe)
- ERPA must be contracted (not spot) as a condition precedent for financial close

---

## 2. Capital Expenditure

### 2.1 CAPEX Breakdown

| Category | Cost (USD) | Notes |
|---|---|---|
| Gas extraction system (30 wells, headers, blower) | 160,000 | From P7-02 equipment schedule |
| Gas treatment (H₂S, moisture removal) | 55,000 | |
| Enclosed ground flare (1,500 Nm³/hr) | 120,000 | Primary gas destruction device |
| Gas monitoring and SCADA | 60,000 | Continuous CH₄, O₂, H₂S, flow measurement |
| CHP engine and electrical BOP | 570,000 | 1× J320 + switchgear (Phase 1 only) |
| Surface cover repair | 120,000 | Clay + geomembrane; from P7-02 |
| Civil works (compound, control room, fencing) | 80,000 | Portakabin control room |
| **Equipment + civil subtotal** | **1,165,000** | |
| Development costs | 280,000 | VCS registration, PDD, DOE, legal |
| Project management + commissioning | 120,000 | |
| Owner's engineer | 80,000 | |
| Contingency (15%) | 174,750 | |
| DSRA capitalisation (6 months debt service) | 180,000 | Funded at financial close |
| **Total CAPEX** | **1,999,750** | |

**Round figure for modelling: USD 2.0M (flare-primary); USD 3.0M (with full Phase 1 CHP)**

For DFI underwriting: **USD 3.0M total project cost** (CHP included; moderate contingency).

### 2.2 CAPEX Phasing

| Phase | Timing | Cost |
|---|---|---|
| Phase 1 — Development and permitting | Month 1–18 | USD 480,000 |
| Phase 2 — Well field + flare installation | Month 18–24 | USD 720,000 |
| Phase 3 — CHP + grid connection | Month 22–30 | USD 1,300,000 |
| Commissioning contingency | Month 28–32 | USD 500,000 |

---

## 3. Revenue Model

### 3.1 Carbon Revenue (Primary)

**ERPA: Step-down P90 contracted volumes (from P7-04):**

| Period | Contracted volume | Price | Annual ERPA revenue |
|---|---|---|---|
| Years 1–3 | 45,000 tCO₂e | USD 12.00 | USD 540,000 |
| Years 4–6 | 35,000 tCO₂e | USD 12.50 | USD 437,500 |
| Years 7–9 | 24,000 tCO₂e | USD 13.00 | USD 312,000 |
| Years 10–12 | 16,000 tCO₂e | USD 13.00 | USD 208,000 |

**Spot market upside (P50 minus P90 differential):**

| Period | P50 credits | ERPA contracted | Spot credits | Spot price | Spot revenue |
|---|---|---|---|---|---|
| Years 1–3 | 66,500 avg | 45,000 | 21,500 | USD 13 | USD 279,500/yr |
| Years 4–6 | 50,600 avg | 35,000 | 15,600 | USD 13 | USD 202,800/yr |
| Years 7–9 | 35,000 avg | 24,000 | 11,000 | USD 13 | USD 143,000/yr |

**Total carbon revenue (contracted + spot):**
- Years 1–3: USD 540,000 + USD 279,500 = **USD 819,500/year**
- Years 4–6: USD 437,500 + USD 202,800 = **USD 640,300/year**
- Years 7–9: USD 312,000 + USD 143,000 = **USD 455,000/year**
- Years 10–12: USD 208,000 + ~USD 60,000 spot = **USD 268,000/year**

**For DSCR calculation (DFI bankable carbon):**
- DFI applies 50% haircut to contracted ERPA revenue
- DFI does NOT include spot revenue in base DSCR
- Bankable carbon: 50% × USD 540,000 = **USD 270,000/year** (Years 1–3)

### 3.2 Electricity Revenue (Secondary; Declining)

```
Years 1–3: 500 kW × 5,500 hr/year × USD 0.09/kWh = USD 247,500/year
Years 4–6: 500 kW × 4,500 hr/year × USD 0.09/kWh = USD 202,500/year
Years 7–8: 500 kW × 2,500 hr/year × USD 0.09/kWh = USD 112,500/year
Year 9 onwards: Engine decommissioned; zero electricity revenue
```

**Electricity offtake:** Captive supply to nearby industrial user; USD 0.09/kWh industrial PPA; no DISCO intermediary.

**DFI treatment of electricity:** Standard 80% utilisation haircut applied. Bankable electricity:
- Years 1–3: USD 247,500 × 80% = **USD 198,000/year**
- Year 4–6: USD 202,500 × 80% = **USD 162,000/year**

### 3.3 Revenue Summary (Bankable for DSCR)

| Year | Bankable carbon (50% ERPA) | Bankable electricity (80%) | Total bankable CFADS |
|---|---|---|---|
| 1 | 270,000 | 198,000 | 468,000 |
| 2 | 270,000 | 198,000 | 468,000 |
| 3 | 270,000 | 198,000 | 468,000 |
| 4 | 218,750 | 162,000 | 380,750 |
| 5 | 218,750 | 162,000 | 380,750 |
| 6 | 218,750 | 162,000 | 380,750 |
| 7 | 156,000 | 90,000 | 246,000 |
| 8 | 156,000 | 90,000 | 246,000 |
| 9 | 156,000 | 0 | 156,000 |
| 10 | 104,000 | 0 | 104,000 |
| 11 | 104,000 | 0 | 104,000 |
| 12 | 104,000 | 0 | 104,000 |

---

## 4. Operating Expenditure

### 4.1 Annual OPEX

| Category | Years 1–3 (USD) | Notes |
|---|---|---|
| O&M personnel (3 FTE: 1 engineer + 2 operators) | 90,000 | Nigerian market rate; USD equivalent |
| Engine maintenance (major overhaul + consumables) | 75,000 | ~USD 15/MWh on 500 kW × 5,500 hr |
| Flare maintenance | 8,000 | Annual inspection; burner parts |
| H₂S iron sponge media replacement | 15,000 | 4× media changes/year at USD 3,750 each |
| Gas monitoring + calibration | 12,000 | Sensors, calibration gases, annual service |
| Insurance (property + liability + BI) | 30,000 | 1% of CAPEX |
| Carbon MRV + VCS verification | 32,000 | Annual DOE verification (P7-07) |
| Site and LAWMA land rent | 20,000 | LASCA agreement; annual payment |
| General and administrative | 15,000 | Accounting, bank fees, miscellaneous |
| **Total OPEX (Years 1–3)** | **297,000** | |

| Period | OPEX notes | Estimated OPEX |
|---|---|---|
| Years 4–6 | Engine reduced hours; media costs lower | USD 260,000/year |
| Years 7–8 | Engine declining; lower maintenance | USD 210,000/year |
| Years 9–12 | Flare-only; no engine OPEX | USD 150,000/year |

### 4.2 CFADS Calculation

**CFADS = Total actual revenue − OPEX − Taxes − DSRA top-up**

| Year range | Total actual revenue | OPEX | EBITDA | Estimated CFADS |
|---|---|---|---|---|
| Years 1–3 | USD 819,500 (carbon) + USD 247,500 (elec) = USD 1,067,000 | USD 297,000 | USD 770,000 | ~USD 690,000 |
| Years 4–6 | USD 640,300 + USD 202,500 = USD 842,800 | USD 260,000 | USD 582,800 | ~USD 524,500 |
| Years 7–8 | USD 455,000 + USD 112,500 = USD 567,500 | USD 210,000 | USD 357,500 | ~USD 321,750 |
| Years 9–12 | USD 268,000 (declining) | USD 150,000 | USD 118,000 | ~USD 106,200 |

---

## 5. Debt Assumptions

### 5.1 Capital Structure

| Component | Amount | % of CAPEX |
|---|---|---|
| DFI senior debt | USD 1,950,000 | 65% |
| Developer equity | USD 1,050,000 | 35% |
| **Total project cost** | **USD 3,000,000** | **100%** |

**Note:** 65% leverage is conservative for DFI P7 — reflecting carbon-primary risk and declining resource. Standard pipeline projects achieve 70% leverage; P7 is limited to 65% due to short debt tenor and declining CFADS profile.

### 5.2 Debt Terms

| Parameter | Value |
|---|---|
| Principal | USD 1,950,000 |
| Interest rate | SOFR + 400 bps (~7.75% at SOFR 3.75%) |
| Tenor | 10 years (shorter than other project types) |
| Grace period | 18 months post-COD |
| Repayment | Sculpted semi-annual; front-loaded to match declining CFADS |
| DSRA | 6 months debt service (~USD 180,000) |
| Security | ERPA assignment; account pledge; share pledge |

**Annual debt service (flat equivalent, before sculpting):**
```
P = USD 1,950,000; r = 7.75%/year; n = 10 years
Annual payment = P × r(1+r)^n / ((1+r)^n - 1)
= 1,950,000 × 0.0775 × (1.0775)^10 / ((1.0775)^10 - 1)
= 1,950,000 × 0.0775 × 2.1063 / 1.1063
= 1,950,000 × 0.1475 = USD 287,625/year
```

**Sculpted repayment — declining CFADS requires heavy front-loading:**
- Years 1–3: Annual debt service USD 380,000 (higher principal in peak years)
- Years 4–6: Annual debt service USD 280,000
- Years 7–9: Annual debt service USD 180,000
- Year 10: Balloon sweep + remaining principal

---

## 6. DSCR Analysis

### 6.1 Base Case DSCR (DFI Conservative — 50% Carbon + 80% Electricity)

| Year | Bankable CFADS | Debt service | DSCR |
|---|---|---|---|
| 1 | 468,000 | 380,000 | **1.23x** |
| 2 | 468,000 | 380,000 | **1.23x** |
| 3 | 468,000 | 380,000 | **1.23x** |
| 4 | 380,750 | 280,000 | **1.36x** |
| 5 | 380,750 | 280,000 | **1.36x** |
| 6 | 380,750 | 280,000 | **1.36x** |
| 7 | 246,000 | 180,000 | **1.37x** |
| 8 | 246,000 | 180,000 | **1.37x** |
| 9 | 156,000 | 130,000 | **1.20x** |
| 10 | 104,000 | 68,000 (sweep) | **1.53x** |

**Minimum DSCR: 1.20x (Year 9) — below DFI minimum of 1.30x.**

**Intervention required for Years 1–3 and Year 9.**

### 6.2 Fix: DFI Spot Revenue Floor Credit

If DFI accepts a **conservative spot price floor** credit (USD 10/tCO₂e; 50% of estimated spot volume):

Additional bankable revenue:
- Years 1–3: 50% × 21,500 tCO₂e × USD 10 = USD 107,500/year

| Year | Revised bankable CFADS | Debt service | DSCR |
|---|---|---|---|
| 1–3 | 468,000 + 107,500 = 575,500 | 380,000 | **1.52x** |
| 9 | 156,000 + 30,000 = 186,000 | 130,000 | **1.43x** |

**With spot floor credit: All years exceed 1.30x. Viable.**

**Alternative fix: Reduce debt tenor to 9 years and increase Year 1–9 payments slightly:**
- Eliminates Year 10 tail; all debt service covered in Years 1–9 when CFADS is higher.

### 6.3 Downside DSCR (P90 Credits; No Spot; No Electricity)

| Year | Carbon-only CFADS (50% contracted) | Debt service (sculpted) | Stress DSCR |
|---|---|---|---|
| 1–3 | 270,000 | 380,000 | **0.71x** — NOT covered |

**Conclusion:** Carbon-only stress test FAILS at standard DFI thresholds. P7 **requires electricity revenue to cover debt service** even in the flare-primary scenario.

**Model requirement:** Electricity PPA must be contracted before financial close. Flare-only (Option A) is NOT bankable at this CAPEX level unless CAPEX is reduced to <USD 1.5M (well field + flare only; no engine).

---

## 7. Returns Analysis

### 7.1 Equity Returns

| Metric | Value | Notes |
|---|---|---|
| Equity investment | USD 1,050,000 | 35% of CAPEX |
| Equity IRR | ~26–32% | High return for small CAPEX; rapid payback |
| Equity payback | ~4–5 years | Carbon cash flow very strong in Years 1–3 |
| Project IRR | ~18–22% | |
| DSCR min (base case) | 1.23x (Year 1–3) | With spot floor credit: 1.52x |
| LLCR | ~1.45x | Net of DSRA |

**High equity IRR reflects:** Small CAPEX; no gate fee revenue dilution; carbon spot upside entirely retained by equity after ERPA delivery.

### 7.2 Sensitivity Analysis

| Scenario | Variable change | DSCR impact | IRR impact |
|---|---|---|---|
| Gas decline faster than model | k=0.15 (vs. 0.12 base) | DSCR −0.15x in Year 7+ | IRR −5% |
| Carbon price drops to USD 9/tCO₂e | Price −25% | DSCR −0.20x | IRR −6% |
| Engine decommissioned in Year 5 | Electricity ends Year 5 | DSCR Year 6: 1.18x (borderline) | IRR −3% |
| Pre-issuance financing (USD 400K) | Reduces equity to USD 650K | Same DSCR; equity IRR increases | IRR +8% |
| ERPA buyer defaults | Carbon contracted stops | DSCR < 1.0x (fatal) | N/A |

**Most sensitive variable: ERPA buyer credit risk.** Mitigant: IFC-grade corporate buyer; direct agreement to lenders; ERPA assignment.

---

## 8. Flare-Only (Option A) Financial Assessment

If CHP engine is excluded (flare-only from COD):

| Metric | Flare-only |
|---|---|
| CAPEX | USD 1.5–1.8M |
| Debt (65%) | USD 975,000–1,170,000 |
| Annual debt service (8-year tenor) | USD 175,000 |
| CFADS from carbon only (50% × USD 540,000) | USD 270,000 |
| DSCR Year 1–3 | **1.54x** |
| Equity IRR | ~28–35% |

**Flare-only is MORE bankable than CHP option** — lower CAPEX means lower debt service; carbon revenue alone comfortably covers debt service.

**Trade-off:** No electricity revenue (reduces total CFADS); but avoids engine OPEX (saves USD 75,000/year); overall equity cash flow may be higher in flare-only.

**Recommendation:** Develop both options to feasibility and choose based on electricity offtake availability. If captive industrial PPA within 2 km is confirmable → CHP. If not → Flare-only is preferred.

---

## 9. Pre-Issuance Financing Structure

Carbon buyer pre-issuance advance (from P7-04):

| Item | Value |
|---|---|
| Pre-issuance advance | USD 400,000 |
| Price | USD 8/tCO₂e for 50,000 tCO₂e |
| Timing | 12 months before COD |
| Repayment | Deliver 50,000 tCO₂e to buyer in Year 1 at USD 8 (discount vs. contracted USD 12) |
| Effect | Reduces equity required at FC by ~USD 400,000 |

**Revised equity structure with pre-issuance:**
- Total CAPEX: USD 3,000,000
- Pre-issuance: (USD 400,000) — quasi-equity from buyer
- DFI debt: USD 1,950,000
- Developer equity: USD 650,000 (22% of CAPEX)
- **Developer equity IRR increases to ~40–50% on lower equity base**

**Caveat:** Developer sacrifices approximately USD 200,000 in Year 1 carbon revenue by selling at USD 8 vs. contracted USD 12 (50,000 × USD 4 discount = USD 200,000 loss). Net benefit requires modelling.

---

*Document version 1.0 — March 2026*
