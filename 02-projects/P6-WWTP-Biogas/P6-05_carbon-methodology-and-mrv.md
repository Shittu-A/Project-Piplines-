# P6-05 — Carbon Methodology and MRV: WWTP Biogas
*Last updated: March 2026 | Part of: 02-projects/P6-WWTP-Biogas*

---

## 1. Applicable Methodology

### 1.1 VCS AMS-III.H

**AMS-III.H — Methane recovery in wastewater treatment**

This is the standard small-scale VCS methodology for WWTP biogas recovery projects. It credits:
1. Methane that would have escaped from anaerobic treatment or open digesters in baseline
2. Grid electricity displaced by CHP generation
3. Less project emissions (CO₂ from combustion; biogas slip)

**Scale limit:** < 60,000 tCO₂e/year (all Nigerian WWTP sites qualify as small-scale)

**Baseline scenario:** Without the project, WWTP continues to operate digesters but vents biogas to atmosphere uncontrolled. In practice, Nigerian WWTP digesters often vent biogas directly — this makes the baseline determination straightforward.

**Alternative:** ACM0014 (large-scale equivalent) — not needed for Nigerian WWTP sites; use AMS-III.H.

### 1.2 Gold Standard

Gold Standard has an equivalent methodology for WWTP biogas:
- SDG benefits are strong for WWTP: community health (improved wastewater treatment), employment, reduced air pollution from vented methane
- GS premium: USD 18–25/tCO₂e for WWTP methane projects
- Recommendation: Pursue GS for Abuja Central (FCT visibility; SDG reporting for government)

### 1.3 PoA Registration (Recommended)

Register all Nigerian WWTP biogas projects under a **single VCS/GS Programme of Activities (PoA)**:

**Nigeria WWTP Biogas PoA:**
- Programme of Activities registered once (USD 35,000–50,000 one-time cost)
- Individual WWTP sites added as Component Project Activities (CPAs) at USD 8,000–15,000 each
- Aggregated credit volume makes ERPA negotiation with corporate buyers viable
- PoA operator: Developer (or an NGO/development agency as programme coordinator)

Cost savings vs. standalone registration per site:
- Standalone registration per WWTP: USD 50,000–80,000 each
- PoA: USD 50,000 once + USD 10,000 per CPA
- For 5 sites: Standalone = USD 350,000; PoA = USD 100,000 → USD 250,000 savings

---

## 2. AMS-III.H Methodology Application

### 2.1 Baseline Determination

**Baseline CH₄ emissions from uncontrolled WWTP digester:**

The AMS-III.H baseline emission factor depends on the baseline wastewater treatment system:
- If baseline has no anaerobic digestion: CH₄ generated from uncontrolled decomposition in lagoons/open channels
- If baseline has anaerobic digestion (as at Nigerian WWTPs) with no gas capture: CH₄ vented from digester domes

**For Nigerian WWTPs with existing digesters (no capture):**
```
AMS-III.H Emission Factor approach:
  EF_CH₄ = MCF × B₀ × ρ_CH₄ × GWP_CH₄

Where:
  MCF = 0.8 (methane correction factor for controlled anaerobic digestion = 0.8, per IPCC)
  B₀ = maximum CH₄ producing capacity = 0.21 m³ CH₄/kg COD removed (IPCC default for wastewater)
  ρ_CH₄ = 0.000717 t CH₄/Nm³
  GWP_CH₄ = 30 (AR5)
```

**Simplified: Use measured methane generation from existing digester (actual measurement approach):**

If existing digesters are producing gas (even venting uncontrolled), temporary flow measurement gives actual baseline:
- Install temporary gas flow meter on existing digester vent for 30 days
- Actual vented CH₄ = most accurate baseline for additionality demonstration
- Baseline = all methane that would continue to be vented without project

### 2.2 Project Emissions

| Source | Emission | Method |
|---|---|---|
| Engine CO₂ (combustion) | ~0.2 kg CO₂/kWh generated | IPCC biogas combustion factor × generation |
| Biogas methane slip (engine) | 0.3–0.8% of CH₄ consumed | Manufacturer specification; measured annually |
| Fugitive emissions from new gas handling | < 0.1% of CH₄ produced | Annual leak survey |

### 2.3 Net Credit Calculation

**Abuja Central WWTP (1.0 MW, no grease trap scenario):**

```
Step 1: Baseline methane from sewage sludge digestion (measured or modelled)
= 669 Nm³ CH₄/day × 365 × 0.000717 t CH₄/Nm³ × GWP30
= 669 × 365 × 0.000717 × 30 = 5,251 tCO₂e/year (sludge methane only)

Step 2: Project CH₄ captured and used (vs. vented)
= 669 Nm³ CH₄/day × 95% capture efficiency = 635 Nm³/day captured
Credits from capture: 635/669 × 5,251 = 4,988 tCO₂e/year

Step 3: Add grid displacement (1,000 kW CHP; 92% availability)
= 1,000 × 8,059 hours × 0.43 kgCO₂/kWh × 10⁻³ = 3,465 tCO₂e/year

Step 4: Less project emissions
Engine CO₂: 1,000 kW × 8,059 h × 0.25 kgCO₂/kWh × 10⁻³ = 2,015 tCO₂e
Engine methane slip: 669 × 0.005 × 0.000717 × 30 × 365 = 26 tCO₂e
Total project emissions: 2,041 tCO₂e

Step 5: Net credits
= 4,988 + 3,465 − 2,041 = 6,412 tCO₂e/year

Buffer pool (10%): 641 tCO₂e
Net tradeable: 5,771 tCO₂e/year
```

**With grease trap co-digestion (Abuja full case, 1.4 MW):**
- Additional CH₄ from grease trap: 3,528 Nm³/day captured
- Additional credits: ~9,000 tCO₂e/year
- Total net credits: ~14,770 tCO₂e/year

---

## 3. MRV Monitoring Plan

### 3.1 Key Monitoring Parameters

| Parameter ID | Parameter | Unit | Method | Frequency |
|---|---|---|---|---|
| WW-01 | Influent wastewater flow | m³/day | Flow meter at WWTP inlet (existing or new) | Continuous |
| WW-02 | Influent COD/BOD | mg/L | Monthly lab sample | Monthly |
| WW-03 | Biogas flow from digesters | Nm³/hr | Thermal mass flow meter at each digester gas outlet | Continuous |
| WW-04 | CH₄ concentration in biogas | % | Online gas analyser (per digester) | Continuous |
| WW-05 | Biogas to CHP engine | Nm³/hr | Fiscal flow meter at engine inlet | Continuous |
| WW-06 | Biogas to flare | Nm³/hr | Flow meter on flare branch | Continuous |
| WW-07 | Electricity generated (CHP) | kWh | Class 0.5 fiscal meter | Continuous |
| WW-08 | Grease trap waste received (if applicable) | m³/delivery | Weighbridge + flow meter at reception tank | Per delivery |
| WW-09 | Grease trap COD/FOG content | mg/L; % | Weekly lab sample from reception tank | Weekly |
| WW-10 | Fugitive emissions (annual survey) | % CH₄ ambient | Portable FID walkover; all gas components | Annual |

### 3.2 Data Management

WWTP sites typically have existing SCADA systems (often old and unreliable). Options:
1. **Integrate with existing WWTP SCADA** (if modern): Add gas monitoring points; no new system
2. **Standalone MRV data logger**: Endress+Hauser Memograph M RSG45 (dedicated to gas MRV)
3. **Cloud-based platform**: Wago-I/O system + MQTT to cloud dashboard (modern; low cost)

Recommended: Standalone MRV data logger (Option 2) for initial projects. Integration with WWTP SCADA as upgrade once relationship with operator matures.

**Data retention:** 7 years minimum (VCS requirement).

### 3.3 Waste Volume Monitoring for Grease Trap

AMS-III.H credit calculation for co-digestion relies on measured waste quantities:
- Grease trap tanker weighbridge: Every delivery recorded (date, volume, tanker ID, source)
- Monthly COD test of grease trap waste: Determines actual biogas potential
- COD load × emission factor = additional baseline credits

---

## 4. Verification Process

### 4.1 DOE and Frequency

Same DOE recommendations as P1-05 (DNV or Bureau Veritas).

For PoA programmes:
- PoA validation: One-time; DOE validates the programme design document and monitoring protocol
- CPA verification: Annual; each CPA (WWTP site) verified; consolidated into PoA monitoring report
- DOE reviews all CPAs simultaneously → reduces per-site cost

### 4.2 First Verification Timeline

```
COD + 6 months: PoA MRV system running; first monitoring data collected
COD + 12 months: First 12-month monitoring period complete
COD + 14–16 months: DOE verification (site visit + data review)
COD + 16–18 months: VCS/GS credits issued
```

For PoA: Add 6 months to timeline for first credits (PoA registration requires additional processing time vs. standalone project).

### 4.3 Verification Cost for PoA

| Activity | Cost (USD) |
|---|---|
| PoA Programme Document (PPD) validation (one-time) | USD 40,000–60,000 |
| First CPA-DT (CPA Design Document Template) validation | USD 15,000–25,000 |
| Each additional CPA added (registration) | USD 8,000–15,000 |
| Annual PoA verification (all active CPAs) | USD 30,000–50,000 total |
| Per-CPA annual verification (if separately verified) | USD 10,000–18,000 each |

**Annual MRV budget per WWTP site:** USD 20,000–30,000/year (as part of PoA).

---

## 5. DNA Engagement for WWTP PoA

FMEnv DNA engagement for the WWTP Biogas PoA:
- Present as a national programme (not single project) → stronger NDC impact narrative
- Request blanket LOA for the PoA: All CPAs (all Nigerian WWTP sites) covered under one LOA
- Frame as: Nigeria's first nationally coordinated WWTP biogas programme — demonstrating government commitment to waste methane destruction

DNA blanket LOA for PoA is precedent in other African countries (Uganda, Kenya). FMEnv may request annual reporting on programme progress as condition of LOA.

---

## 6. Carbon Revenue Integration with Project Finance

**Carbon for WWTP PoA:**

At individual site level (500 kW Abuja, ~5,800 tCO₂e/year tradeable):
- Small volume makes individual site ERPA difficult (most buyers want ≥ 50,000 tCO₂e/year)
- **Solution:** PoA-level ERPA: Aggregate 5–10 sites = 30,000–60,000 tCO₂e/year → viable ERPA volume

**PoA-level ERPA structure:**
- Developer (as PoA operator) enters single ERPA for PoA programme output
- Each new CPA added to PoA contributes to ERPA delivery obligation
- ERPA buyer: European corporate with GS/WWTP preference (water utilities, food & beverage)
- Price: USD 18–22/tCO₂e (GS WWTP; community co-benefits)

**DFI bankability of PoA carbon:**
- Lenders for individual CPA projects receive comfort from PoA-level ERPA (not just single-site)
- PoA ERPA reduces delivery risk (if one CPA underperforms, others compensate)
- This is a key bankability advantage of the PoA structure vs. standalone registration

---

*Document version 1.0 — March 2026*
