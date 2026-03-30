# P4-05 — Carbon Methodology and MRV: MSW-AD
*Last updated: March 2026 | Part of: 02-projects/P4-MSW-AD*

---

## 1. Applicable Methodologies

### 1.1 VCS Methodologies

**Primary: ACM0022 — Alternative waste treatment processes**

ACM0022 credits the GHG reduction from diverting waste from uncontrolled landfill disposal to an alternative treatment process (anaerobic digestion). The baseline is uncontrolled landfill disposal of the OFMSW — where it would generate methane and vent to atmosphere.

**Scope of credits under ACM0022:**
1. Avoided landfill methane from waste diversion
2. Biogas utilisation (electricity generation) — additional credit component
3. Grid electricity displacement

**Applicability conditions:**
- Waste diverted from landfill or open disposal
- Waste would have been deposited at a site with uncontrolled methane emissions
- MSW-AD qualifies in Nigeria as open landfilling is the baseline (no controlled LFG capture at Nigerian landfills)

**Scale:** ACM0022 has no scale limit → use for projects > 60,000 tCO₂e/year (Agbara likely < 60,000; may use small-scale equivalent)

**Alternative: AMS-III.D — Methane recovery in animal/MSW solid waste**

AMS-III.D is the small-scale counterpart focused on methane recovery from solid waste AD. For projects where methane recovery is the primary crediting activity (vs. waste diversion in ACM0022).

**Recommended approach:** Use ACM0022 as primary methodology. If annual credits < 60,000 tCO₂e, AMS-III.D is also applicable and simpler — confirm which provides higher credit volume via pilot calculation.

### 1.2 Gold Standard Methodology

**GS MSW-AD Methodology** (based on ACM0022 framework; GS-specific monitoring requirements)

Gold Standard requires mandatory stakeholder consultation (quarterly in first 2 years; annual thereafter) and SDG impact reporting. For MSW-AD at Agbara:

**SDG contributions to document:**
- SDG 7 (Affordable Clean Energy): Clean electricity to Agbara industrial estate
- SDG 11 (Sustainable Cities): Improved waste management; reduced landfill
- SDG 12 (Responsible Consumption): Organic waste recovery
- SDG 13 (Climate Action): Methane destruction; carbon credits
- SDG 15 (Life on Land): Compost improves soil health; reduces chemical fertiliser dependency

**GS credit premium vs. VCS:**
- GS MSW-AD credits with SDG label: USD 18–25/tCO₂e
- VCS ACM0022 credits: USD 10–15/tCO₂e
- Additional GS development cost: USD 20,000–35,000 (stakeholder consultation process)
- Premium justification: 40,000 tCO₂e/year × USD 8 premium = USD 320,000/year additional revenue vs. cost of USD 35,000 → GS is NPV-positive

**Recommendation:** Gold Standard registration for Agbara if Nestlé is the offtaker (Nestlé explicitly requires GS for voluntary carbon claims). VCS ACM0022 for other sites where buyer preference for VCS is confirmed.

---

## 2. Baseline Determination

### 2.1 Baseline Scenario

The baseline is the continuation of current waste management practice: uncontrolled disposal at a landfill with no gas capture system.

**Nigerian baseline conditions:**
- All major Nigerian landfills have no active LFG capture
- Waste disposed in open uncontrolled conditions or semi-engineered landfill
- 100% of biodegradable methane vents to atmosphere in baseline
- Grid electricity is generated from fossil fuels (Nigeria grid: ~99% fossil; average emission factor 0.43 kgCO₂e/kWh)

**Additionality:**
MSW-AD in Nigeria is definitively additional. Common practice test:
- Zero operating MSW-AD facilities in Nigeria (2026)
- Gate fee revenue alone insufficient for project returns (positive barrier test)
- Technology not routinely used in sector context (investment barrier)
- No regulatory mandate for organic waste recovery (no regulatory exception)

### 2.2 Baseline GHG Calculation

**Avoided landfill methane per tonne of OFMSW diverted (ACM0022):**

```
Degradable organic carbon (DOC) in OFMSW:
  DOC_f = 0.50 × DOC (fraction of degradable organic carbon that decomposes = 50%)
  DOC of Nigerian OFMSW = 0.14–0.18 kg C/kg waste (food-rich waste)

MCF (Methane correction factor for uncontrolled landfill) = 0.6 (semi-aerobic conditions in open dump)

CH₄ generation fraction: F = 0.5 (50% by volume in landfill gas)

Fraction of organic carbon converted to CH₄:
  GDOC = 16/12 × F × MCF × DOC_f × DOC
  GDOC = (16/12) × 0.5 × 0.6 × 0.5 × 0.16 = 0.032 kg CH₄/kg waste

CO₂e per tonne OFMSW (at GWP100 = 30):
  0.032 × 1,000 × 30 = 960 kgCO₂e/tonne = 0.96 tCO₂e/tonne OFMSW
```

**This is the avoided emission per tonne diverted.** The project emission from anaerobic digestion (CO₂ from combustion, residual methane slip) must be subtracted.

**Annual avoided landfill emissions (500 t/day input; 325 t/day OFMSW):**
```
325 t OFMSW/day × 365 × 0.96 tCO₂e/t = 113,880 tCO₂e/year (gross avoided)
Less project emissions: ~8,000 tCO₂e (engine CO₂ + biogas slip)
Net avoided: ~105,880 tCO₂e/year (gross before buffer)
```

**Plus additional credits:**
- Avoided grid displacement: 24,900 MWh × 0.43 kgCO₂/kWh = ~10,707 tCO₂e
- Less digester fugitive emissions: ~1,500 tCO₂e

**Total gross credits: ~115,087 tCO₂e/year**
**Less VCS buffer (10% for Nigerian first-project risk): 11,509 tCO₂e**
**Net registered credits: ~103,578 tCO₂e/year**

*This is a substantial credit volume. For lender DSCR purposes, use conservative estimate of 40,000 tCO₂e/year contracted (at 39% of calculated gross, applied very conservatively).*

---

## 3. MRV Monitoring Plan

### 3.1 Key Monitoring Parameters

**Waste input monitoring (feedstock basis for credits):**

| Parameter ID | Parameter | Unit | Method | Frequency |
|---|---|---|---|---|
| WST-01 | Total waste received | tonnes | Calibrated weighbridge | Continuous (every vehicle) |
| WST-02 | Waste composition (OFMSW fraction) | % by weight | Monthly manual sort + trommel calibration | Monthly sample |
| WST-03 | Moisture content of OFMSW | % | Oven-dry test in site lab | Weekly sample |
| WST-04 | Volatile solids (VS) of OFMSW | % of dry weight | Weekly lab analysis (send to NASC-accredited lab) | Weekly |
| WST-05 | Reject fraction (non-OFMSW) | tonnes | Weighbridge at reject skip | Daily |

**Biogas production monitoring:**

| Parameter ID | Parameter | Unit | Method | Frequency |
|---|---|---|---|---|
| AD-01 | Biogas flow from each digester | Nm³/hr | Thermal mass flow meter at digester outlet | Continuous |
| AD-02 | Total biogas to engines | Nm³/hr | Fiscal flow meter at engine manifold | Continuous |
| AD-03 | Biogas to flare (waste) | Nm³/hr | Flow meter on flare branch | Continuous |
| AD-04 | CH₄ concentration | % volume | Online gas analyser (per digester dome) | Continuous |
| AD-05 | H₂S concentration | ppm | Online H₂S monitor | Continuous |
| AD-06 | Digester temperature | °C | PT100 RTD in each digester | Continuous |
| AD-07 | Fugitive emissions (digester) | % CH₄ ambient | Annual measurement per IFC protocol | Annual survey |

**Electricity generation:**

| Parameter ID | Parameter | Unit | Method |
|---|---|---|---|
| GEN-01 | Gross electricity generated | kWh | Class 0.5 fiscal meter; NERC-sealed |
| GEN-02 | Net electricity delivered to offtaker | kWh | Fiscal meter at delivery point |
| GEN-03 | Grid emission factor (Nigeria) | kgCO₂e/kWh | IEA/NIGELEC published annual factor |

### 3.2 Digester Fugitive Emission Measurement

A unique monitoring requirement for MSW-AD (not required for LFGE) is measurement of fugitive methane from:
1. Digestate handling (open digestate tanks, dewatering, composting)
2. Digester cover leaks (gas dome integrity)
3. Compost maturation (residual methane from incompletely stabilised digestate)

**Method:** Annual walkover survey using portable flame ionisation detector (FID) or optical gas imaging (OGI) camera. Survey all potential emission points. Calculate total fugitive volume using EPA OTM-33A method. Subtract from gross credits in annual monitoring report.

**Digestate carbon stability monitoring:**
- DOC (dissolved organic carbon) of compost final product: quarterly test
- CH₄ potential of final compost: BMP residual test (annually)
- If compost retains significant CH₄ potential: indicates under-maturation; extend composting time
- Low residual methane potential = GHG stability certification for compost as soil carbon amendment

---

## 4. Verification Process

### 4.1 DOE Selection

Same DOE recommendations as P1-05:
- DNV or Bureau Veritas for ACM0022 verification
- EPIC (Environmental Protection Industry Center, Nigeria): NESREA-registered; can assist with domestic carbon market compliance

For Gold Standard projects: DOE must additionally verify SDG impact claims. DNV has GS SDG verification capability.

### 4.2 Verification Frequency

| Year | Event |
|---|---|
| Year 1 | PDD preparation + DOE validation |
| Year 2 | VCS/GS registration completed |
| Year 3 | First verification (12-month monitoring period); credits issued |
| Year 3+ | Annual verification (GS requires 2 site visits/year in first 2 years) |

### 4.3 MRV Budget

| Activity | Annual cost (USD) |
|---|---|
| Weighbridge calibration (annual) | USD 3,000 |
| Monthly waste composition analysis (lab) | USD 18,000/year |
| Biogas flow meter calibration (biennial) | USD 5,000/year average |
| Fugitive emissions survey (annual) | USD 12,000 |
| DOE verification (annual) | USD 35,000–55,000 |
| GS stakeholder consultation (if GS) | USD 8,000/year |
| Registry fees (Verra/GS) | USD 8,000/year |
| **Total MRV budget** | **USD 89,000–109,000/year** |

MSW-AD MRV is more complex and expensive than P1 LFGE due to waste stream monitoring requirements.

---

## 5. Carbon Risk Management

### 5.1 Credit Volume Risk

MSW-AD credit volumes are more variable than LFG because:
- Waste composition varies seasonally → variable DOC content → variable avoided emissions
- Digester performance variations (HRT excursions, inhibition events) → variable biogas capture
- Compost quality issues → residual methane emissions reduce net credits

**Mitigation:**
- Conservative credit volume assumption in ERPA (80% of calculated annual volume)
- 10% overcollateral clause in ERPA: developer commits 10% more credits than contracted to allow for delivery buffer
- Insurance: carbon credit volume guarantee insurance (available from specialist brokers: Evolution Markets, Parhelion)

### 5.2 VCS Buffer Pool

ACM0022 registration requires allocation of 10–15% of credits to VCS buffer pool (non-tradeable insurance pool against project reversal). For Nigerian first-project risk, VCS may apply 15% buffer (higher uncertainty). Budget conservatively:

```
Gross credits: 103,578 tCO₂e/year
VCS buffer (15%): 15,537 tCO₂e/year
Net tradeable credits: 88,041 tCO₂e/year
Conservative model uses: 40,000 tCO₂e/year (45% of tradeable; lender haircut already applied)
```

The gap between calculated and modelled credits provides significant upside headroom — spot market sales in Years 3+ could materially exceed base case.

---

*Document version 1.0 — March 2026*
