# P3-05 — Carbon Methodology and MRV: LFG to Transport Fuel
*Last updated: March 2026 | Part of: 02-projects/P3-LFG-Transport*

---

## 1. Applicable Methodology

### 1.1 VCS ACM0001 — Primary

**ACM0001** applies to P3 for the same reason it applies to P1 and P2: CH₄ is captured from the landfill and destroyed through combustion (in this case, the vehicle engine burning the CNG fuel).

**Scope boundary for P3:**
- Upstream credits: Developer earns credits for CH₄ captured at the landfill and sold as CNG
- The CNG is combusted in vehicle engines → CO₂ released → biogenic CO₂ (zero-rated)
- The developer is the project participant; credits go to the developer's Verra account
- The vehicle fleet operator does NOT receive credits (they receive a low-carbon fuel product)

**ACM0001 applies regardless of end use** — whether the CH₄ is destroyed in a stationary engine (P1), an upgrading process (P2), or a vehicle engine (P3). The baseline in all cases is uncontrolled LFG venting.

### 1.2 Optional: VCS AMS-III.BG — Methane Recovery in Transport Sector

**AMS-III.BG — Methane capture and combustion in transport sector** is a small-scale methodology that explicitly covers biogas/biomethane used as vehicle fuel. Applicable if:
- Annual ER < 60,000 tCO₂e (P3 at 1,500 Nm³/hr may be within range with conservative assumptions)
- Baseline: Vented methane from landfill (same as ACM0001)

**AMS-III.BG advantage:** Specifically references transport fuel as the end use — stronger additionality argument that vehicle fuel application is not common practice in Nigeria. Easier to explain to carbon buyers.

**Recommendation:** Use ACM0001 as primary (scale and established buyer familiarity); reference AMS-III.BG if VVB recommends alternative for the smaller P3 scale.

---

## 2. Additionality

ACM0001 additionality is same as P1 and P2 (uncontrolled venting baseline; no regulatory requirement; no common practice). The additional argument specific to P3:

**Common practice test — specific to transport fuel:**
- No landfill gas vehicle fuel project exists in Nigeria (no operating P3 equivalent)
- Only one Sub-Saharan Africa LFG-to-CNG vehicle fuel project exists (Nairobi, Kenya — Dandora Landfill, 2021)
- P3 is clearly not common practice → additionality confirmed

**Financial additionality:**
- Without carbon credits, P3 revenue = CNG fuel sales only (~USD 925,000/year from P3-01)
- Without carbon: DSCR < 1.0x with USD 5.0M CAPEX (debt service ~USD 650,000/year at 12 years)
- Carbon credits required → financial additionality confirmed

---

## 3. Emission Reduction Calculation

### 3.1 Baseline and Project Emissions

**Calculation consistent with P2-05 (scaled for 1,500 Nm³/hr input):**

```
LFG input: 1,500 Nm³/hr × 52% CH₄ = 780 Nm³/hr CH₄
Annual CH₄: 780 × 8,760 × 85% = 5,803,560 Nm³/year
CH₄ mass: 5,803,560 × 0.000717 = 4,161 t CH₄

Baseline emissions:
BE = 4,161 × (1 − 0.10 oxidation) × 30 GWP = 112,347 tCO₂e

Project emissions (PE):
- Biogenic CO₂ from CNG combustion = 0 (biogenic zero-rating)
- CO₂ from diesel equipment / internal electricity (~15 kW parasitics) = ~100 tCO₂e
- Net PE = ~100 tCO₂e

Net ER gross = 112,347 − 100 = 112,247 tCO₂e
Buffer (10%) = 11,225 tCO₂e
Net tradeable credits = ~101,022 tCO₂e/year
```

**Declining credit schedule:**
| Year | Net tradeable | Notes |
|---|---|---|
| 1 | 101,022 | COD |
| 3 | 88,900 | ~12% resource decline |
| 5 | 77,700 | |
| 8 | 62,100 | |
| 10 | 51,200 | |
| 15 | 32,300 | |

### 3.2 Leakage Assessment

**Leakage for P3 (unique transport fuel consideration):**

ACM0001 requires assessment of whether the project activity causes additional emissions outside the project boundary. For P3:

**Upstream leakage:**
- None — well field and upgrading are on-site

**Downstream leakage:**
- Vehicles using P3 CNG may drive more (rebound effect) — not measured or credited negatively
- CNG compression uses electricity (if from grid): Upstream fossil fuel emissions
- If P3 uses P1 electricity internally: Zero leakage from electricity (same as P2)

**Vehicle tail-pipe emissions:**
- CNG vehicles emit CO₂ from combustion — biogenic CO₂ (zero-rated)
- CNG vehicles also emit NOₓ (regulated; not a credit calculation factor for VCS)

**Conclusion: Leakage = 0** (no fossil fuel consumption in the project boundary if P1 electricity used; no upstream leakage from compression).

---

## 4. Fuel Displacement Carbon Credit Enhancement (Future)

### 4.1 Diesel Displacement Certification

If Nigerian Government or international frameworks create a **Domestic Low Carbon Fuel Standard (LCFS)**:
- P3 CNG displaces diesel (CI ~90–100 gCO₂e/MJ) with landfill CNG (CI ~−30 to −50 gCO₂e/MJ)
- Displacement benefit per MJ: 120–150 gCO₂e
- Annual CNG energy: 2,017 t CH₄/year × 55.6 MJ/kg CH₄ = 112,145 GJ/year
- Additional LCFS credits: 112,145 GJ × 0.130 tCO₂e/GJ = **14,579 tCO₂e/year additional**

**At USD 50/tCO₂e LCFS credit (California equivalent):** USD 728,950/year additional revenue
**At USD 15/tCO₂e (Nigerian LCFS equivalent):** USD 218,685/year additional revenue

This is not in base case but is a meaningful upside option if Nigerian transport decarbonisation policy advances.

### 4.2 CORSIA (Carbon Offsetting and Reduction Scheme for International Aviation)

CORSIA credits are used by airlines to offset flight emissions. VCS credits from landfill gas projects qualify as CORSIA-eligible if:
- Project registered after 2016
- Methodology is VCS ACM0001 (eligible)
- Credits issued after 2024

**CORSIA price premium over standard VCS:** USD 3–8/tCO₂e above standard spot price. Not guaranteed but possible for P3 credits.

---

## 5. MRV Plan

### 5.1 Key Monitoring Parameters (ACM0001 + Transport-Specific)

| Parameter | Method | Frequency | Equipment |
|---|---|---|---|
| LFG flow at blower outlet | Thermal mass flow meter | Continuous | Endress+Hauser t-mass 65 |
| CH₄ concentration at upgrading inlet | Online GC + IR | Continuous | Vaisala GMM70 |
| RNG output flow (fiscal) | Ultrasonic fiscal meter | Continuous | Emerson Daniel |
| CNG dispensed per dispenser | Certified dispenser meter | Per transaction | SON-certified meter |
| Total CNG dispensed to fleet (daily) | Station management system | Daily | Automated log |
| Permeate flow to flare | Inductive flow meter | Continuous | Endress+Hauser |
| Permeate CH₄ concentration | IR analyser | Continuous | |
| Flare operating hours | Hour meter + SCADA | Continuous | SCADA |
| Gas quality (monthly Wobbe + composition) | Independent lab | Monthly | Eurofins/accredited lab |
| CNG dispenser calibration | SON metrology | Annual | Official record |

### 5.2 CNG Dispensing Records — ACM0001 Monitoring

**ACM0001 requires confirmation that all captured CH₄ is combusted.** For P3, this includes:
- CNG dispensed to vehicles: Confirmed by dispenser meter records (vehicles burn CNG in engines)
- Developer retains monthly dispenser records (kg sold per day; by vehicle type if possible)
- Annual submission to VVB: Summary of CNG sold + dispenser calibration certificates
- Permeate to flare: Standard flare monitoring (temperature log; operating hours)

**Mass balance check:**
```
CH₄_in = CH₄ at upgrading inlet (measured)
CH₄_out = CNG dispensed (dispenser meters) + CH₄ in permeate (measured)
Discrepancy < 2%: Acceptable
```

### 5.3 Annual MRV Budget (P3)

| Activity | Annual cost (USD) |
|---|---|
| VVB/DOE annual verification | 30,000 |
| Gas analyser calibration | 15,000 |
| Dispenser meter calibration (SON) | 5,000 |
| Monthly gas quality lab testing | 12,000 |
| Annual monitoring report | 10,000 |
| Carbon developer retainer | 8,000 |
| Verra registry fee | 1,500 |
| **Total** | **81,500** |

---

## 6. ERPA Structure

P3 carbon credits (~101,000 tCO₂e/year; declining) support a meaningful ERPA:

**ERPA recommendation:**
- Contracted tranche (40%): 40,400 tCO₂e/year at USD 12.50 = USD 505,000/year
- Spot tranche (60%): 60,600 tCO₂e × USD 13.50 = USD 818,100/year
- Total Year 1: USD 1,323,100/year

**DFI bankable (50% haircut on contracted):** 50% × USD 505,000 = **USD 252,500/year**

**Carbon buyer for P3:** European corporates with transport decarbonisation narrative preferred:
- UPS/DHL/Maersk (logistics companies with Scope 3 transport emission reduction targets)
- These buyers are particularly interested in credits from projects displacing diesel transport — directly maps to their Scope 3 Category 4 (upstream transportation) emissions
- Premium possibility: USD 13–15/tCO₂e for transport-specific carbon credits

---

*Document version 1.0 — March 2026*
