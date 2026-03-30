# 03-05 — Carbon Revenue Modelling
*Last updated: March 2026 | Part of: 03-financial series*
*Depends on: 04-01, 03-04*

---

## 1. Purpose

This document specifies how carbon credit revenue is modelled in the project financial models. Carbon revenue has a unique profile — it declines or changes shape over time, it is subject to standard-specific rules, and DFI lenders treat it differently from energy revenue. Getting the carbon revenue model right is critical for DSCR calculations and for presenting credible project economics to lenders and investors.

---

## 2. Carbon Credit Generation Curve

### 2.1 LFG Projects (P1, P2, P3, P7)

Landfill gas generation follows a decay curve — it peaks and then declines exponentially as the organic carbon in the waste body is consumed. For active landfills receiving new waste, the gas generation is sustained by new waste inputs but will decline once the landfill closes or reaches capacity.

**Credit generation curve for active landfill (P1, P2, P3):**
- Year 1: Ramp-up (gas collection efficiency increases as well field is developed) — model at 60–70% of design capacity
- Years 2–5: Full production — 100% of design credit volume
- Years 6–15: Gradual decline as waste body matures — apply 2–3% per year decline
- Years 16–20: Continued decline — 3–5% per year decline

**Credit generation curve for closed landfill (P7):**
- Year 1: Ramp-up — 70–80% of peak as wells are commissioned
- Years 2–4: Peak production
- Years 5–15: Exponential decline at 5–8% per year (LandGEM decay rate applied to residual WIP)
- Years 16–20: Low but still positive credit generation

**In the model:** The CARBON tab includes a credit generation multiplier by year, populated from the LFG_GEN tab output. Do not model a flat credit generation line — it misrepresents the resource profile and will be rejected by lender's IE.

### 2.2 AD Projects (P4, P5)

Biogas yield from anaerobic digestion is more stable than LFG because feedstock is continuously replenished. However, apply:
- Year 1: Ramp-up at 80% of design capacity (digester bacteria take 3–6 months to reach stable performance)
- Years 2–20: Stable production; slight decline (0.5–1%/year) for equipment degradation
- Credit generation is therefore more flat-profile than LFG — lenders find this more predictable and may be more willing to credit it in DSCR

### 2.3 WWTP Biogas (P6)

Similar to AD — relatively stable biogas profile from existing digesters. Some year-over-year variation as WWTP flow rates change. Apply ±10% seasonal variation in gas generation; model at the conservative average.

---

## 3. Carbon Revenue Line Items in the Financial Model

### 3.1 Credit Volume by Year

From the CARBON tab:
```
Credits(Year) = Design_Capacity(tCO₂e/year) × Generation_Curve(Year) × Verification_Efficiency
```

Where Verification_Efficiency = 0.92–0.97 (accounts for conservative monitoring and any verification adjustments). Use 0.95 as base case.

### 3.2 Split: Forward Sold vs Spot

```
Credits_Forward(Year) = Credits(Year) × Forward_Sale_Pct
Credits_Spot(Year) = Credits(Year) × (1 − Forward_Sale_Pct)
```

Recommended Forward_Sale_Pct by project:
- P1–P3 (VCS): 40% forward sold
- P4–P5 (GS): 35% forward sold
- P6 (VCS): 30% forward sold
- P7 (VCS): 60% forward sold (carbon is primary revenue; higher certainty required)

### 3.3 Revenue Calculation

```
Carbon_Revenue_Forward(Year) = Credits_Forward(Year) × Forward_Price
Carbon_Revenue_Spot(Year) = Credits_Spot(Year) × Spot_Price(Year)
Total_Carbon_Revenue(Year) = Carbon_Revenue_Forward(Year) + Carbon_Revenue_Spot(Year)
```

Spot_Price(Year) applies annual escalation assumption (base: 3% per year real growth in voluntary carbon prices, reflecting supply-demand trajectory).

### 3.4 DSCR Treatment

```
Carbon_Revenue_for_DSCR(Year) = Carbon_Revenue_Forward(Year) × DFI_Haircut_Factor
```

Where DFI_Haircut_Factor = 0.50 (IFC standard) or as specified in indicative term sheet.

Uncontracted (spot) carbon revenue is excluded from DSCR calculations entirely.

The model maintains two parallel DSCR calculations:
- **DSCR_Primary:** Uses only energy/gate fee revenue + haircut carbon (contracted, 50%)
- **DSCR_Gross:** Uses all revenue streams at full value (for developer and equity investor view)

DFI lenders assess DSCR_Primary. Developer and equity investors use DSCR_Gross for returns analysis.

---

## 4. Timing — When Carbon Revenue Appears

Carbon revenue does not start at COD. There is a lag between project start-up and first credit issuance:

| Milestone | Timing from COD |
|---|---|
| Project registered on Verra/GS registry | Month −6 to +3 (pre-registration possible) |
| First 12-month monitoring period complete | Month +12 |
| Verification by DOE | Month +12 to +18 |
| First credits issued on registry | Month +15 to +21 |
| First credits delivered to forward buyer | Month +15 to +21 |
| First cash receipt from carbon sales | Month +16 to +24 |

**In the model:** Carbon revenue starts in Year 2 of operations (conservative), reflecting the 15–24 month lag from COD to first issuance. Do not include carbon revenue in Year 1 unless there is a specific pre-issuance financing arrangement.

For forward sale agreements: cash may be received before issuance (pre-issuance advance payment by buyer). If a pre-issuance advance is arranged, model it as a deferred revenue item in the balance sheet until credits are formally issued and delivered.

---

## 5. Scenarios for Carbon Revenue

### 5.1 Base Case

| Parameter | Value |
|---|---|
| VCS credit price (forward) | USD 10/tCO₂e |
| VCS credit price (spot, Year 1) | USD 12/tCO₂e |
| GS credit price (forward) | USD 15/tCO₂e |
| GS credit price (spot, Year 1) | USD 18/tCO₂e |
| Annual spot price growth | 3% real |
| Forward sale % | Per project (see Section 3.2) |
| DFI haircut | 50% of contracted carbon revenue |

### 5.2 Downside Case

| Parameter | Value |
|---|---|
| VCS credit price (forward) | USD 7/tCO₂e |
| VCS credit price (spot) | USD 8/tCO₂e |
| Annual spot price growth | 0% (flat real prices) |
| Credit generation | 85% of base case (monitoring conservatism) |

### 5.3 Upside Case

| Parameter | Value |
|---|---|
| VCS credit price (forward) | USD 14/tCO₂e |
| VCS credit price (spot) | USD 18/tCO₂e |
| GS credit price (spot) | USD 28/tCO₂e |
| Annual spot price growth | 5% real (reflecting tightening carbon market) |

### 5.4 Article 6 Upside (Aspirational)

If Article 6 authorisation is obtained for select projects, model as:
- All credits authorised as ITMOs at USD 30–40/tCO₂e
- Replace VCS/GS revenue line with ITMO revenue line in SCENARIOS tab
- This is not the base case — it is an aspirational upside scenario that illustrates the potential impact

---

## 6. Sensitivity Analysis — Carbon Revenue

Run the following single-variable sensitivities (in the SENSITIVITY/CARBON_HAIRCUT tab):

| Variable | Range | Expected DSCR Impact |
|---|---|---|
| Carbon credit price | ±50% from base | Low (P1–P6): < ±0.1x DSCR; High (P7): ±0.3–0.5x DSCR |
| Carbon credit volume | ±30% from base | Low (P1–P6): < ±0.1x DSCR; Medium (P7): ±0.2–0.3x DSCR |
| DFI haircut rate | 0%, 25%, 50%, 75%, 100% exclusion | Moderate impact; helps show robustness |
| Forward sale percentage | 20%, 40%, 60%, 80% | Shows impact of contracting more/less forward |
| First issuance delay | +6 months, +12 months, +18 months | Low impact if project structure doesn't rely on early carbon |

---

## 7. Carbon Costs in OPEX

Carbon revenue comes at a cost — MRV, verification, and registration are project operating costs that must be modelled accurately in the OPEX tab. See `03-03_opex-benchmarks.md` for MRV budget benchmarks. Key point: carbon revenue net of MRV cost is the correct metric for comparing carbon economics. At USD 50,000/year MRV cost on 20,000 tCO₂e/year of credits at USD 12/tCO₂e, the net carbon margin is:

```
Net Carbon Revenue = (20,000 × USD 12) − USD 50,000 = USD 190,000/year
```

MRV costs are broadly fixed regardless of credit volume — projects with higher credit volumes (larger sites, more efficient gas collection) achieve better net margins per tonne.

---

*Document version 1.0 — March 2026*
