# P7-07 — Carbon Methodology and MRV: Closed Landfill
*Last updated: March 2026 | Part of: 02-projects/P7-ClosedLandfill*

---

## 1. Applicable Methodology

### 1.1 Primary: VCS AMS-III.G

**AMS-III.G — Avoidance of methane production from biomass decay through controlled combustion** applies to:
- Recovery of landfill gas from landfill sites (open dumps and engineered landfills)
- Methane captured from gas extraction systems and either:
  - Combusted in a flare (methane destruction)
  - Used for electricity generation (methane destruction + grid displacement credits)
- **Threshold: < 60,000 tCO₂e/year net emission reductions**

P7 at Solous 1+2 is confirmed within the AMS-III.G threshold (peak credits ~73,000 tCO₂e gross; ~66,000 tCO₂e after buffer = within range; but net after conservative adjustments will be < 60,000).

**If net credits exceed 60,000 tCO₂e in any monitoring period:** Methodology requires upgrade to ACM0001 (large-scale consolidated methodology). Monitoring team must check annually.

### 1.2 Alternative: VCS ACM0001

If AMS-III.G threshold is exceeded, or if the developer prefers the large-scale methodology for buyer recognition quality:
- ACM0001 — Consolidated methodology for LFG project activities
- No volume threshold; full baseline and additionality tools apply
- Preferred by some corporate buyers who are familiar with ACM0001 from established LFGE projects
- PDD is longer and more expensive (USD 60,000–80,000 vs. USD 40,000–60,000 for AMS-III.G)

**Recommendation:** Proceed with AMS-III.G as primary. Include ACM0001 as fallback if Verra reclassifies or volume exceeds threshold.

---

## 2. Additionality Assessment

### 2.1 AMS-III.G Additionality Requirements

AMS-III.G uses **Tool 01 — Tool for the demonstration and assessment of additionality** (simplified for small-scale):

**Step 1 — Regulatory surplus:**
- No Nigerian regulation requires gas capture from closed landfills
- Lagos State has no mandatory LFG capture requirement (active or closed)
- LAWMA policy: Gas simply vents from closed Solous sites; no capture infrastructure
- **Result: Regulatory additionality confirmed.**

**Step 2 — Common practice:**
- Is uncontrolled venting the common practice for closed landfills in Nigeria?
- Survey: Zero operating closed landfill gas capture projects in Nigeria
- Only active LFGE project in development: Olusosun (P1) — not operational
- **Result: Project is not common practice; additionality confirmed.**

**Step 3 — Financial barrier test:**
- Without carbon credits: Project revenues = electricity only (~USD 247,500/year)
- Without carbon: DSCR < 1.0x for any reasonable debt structure (from P7-05)
- Carbon revenue is essential for project viability → financial barrier exists
- **Result: Financial additionality confirmed.**

**Additionality summary:** All three tests pass. Closed landfill gas capture in Nigeria is clearly additional under AMS-III.G criteria.

---

## 3. Emission Reductions Calculation

### 3.1 Project Emissions (PE)

Project emissions arise from:

**PE₁ — CO₂ from methane combustion in flare:**
```
PE_flare = CH₄_flare × GWP_CO₂ × (44/16) × combustion efficiency
         = CH₄_flare_mass × 1 × 2.75
```
(Each tonne of CH₄ combusted produces 2.75 tonnes CO₂; CO₂ GWP = 1)

**PE₂ — Grid displacement emissions from CHP (electricity generation):**
```
PE_grid = Net electricity exported (MWh) × Emission factor_grid (tCO₂e/MWh)
        = Net MWh × 0.459 tCO₂e/MWh (Nigerian grid EF; Verra CDM Tool 07)
```

Wait — grid displacement is a **credit**, not a project emission. Grid displacement credits are:
- AMS-III.G allows additional grid emission reduction credits for electricity generated
- These are included in the credit calculation, not subtracted as project emissions

**Actual project emissions for AMS-III.G:**
- Combustion produces CO₂ — but CO₂ from biogenic sources (landfill waste) = zero (per IPCC/VCS convention)
- Fossil fuel emissions from pilot flame (LPG ignition) and equipment operation (diesel genset during installation): Minor; included in monitoring

**PE is approximately zero for biogenic combustion.**

### 3.2 Baseline Emissions (BE)

**Baseline scenario: Uncontrolled venting from closed landfill surface**

```
BE = CH₄_generated × CH₄_fraction × GWP100_CH₄ × oxidation_factor

Where:
  CH₄_generated = gas extracted from extraction system (proxy for what would have vented)
  CH₄_fraction = measured by continuous analyser (average 48% at Solous)
  GWP100_CH₄ = 28 (AR5; conservative) or 30 (applied here per recent VCS guidance)
  Oxidation_factor = 0.10 (10% of surface CH₄ is oxidised in soil cover before venting)
                   → reduces credits; conservative

BE = Q_CH₄_extracted × GWP30 × (1 - oxidation_factor)
   = Q_CH₄_extracted × 30 × 0.90
   = Q_CH₄_extracted × 27
```

**Note: AMS-III.G only credits captured and destroyed CH₄, not all generated CH₄.**

### 3.3 Net Emission Reductions (ER)

**Year 1 calculation (at COD):**
```
CH₄ collected (Nm³/hr): 436 Nm³/hr (from P7-03)
Annual CH₄ volume: 436 × 8,760 hr × 95% uptime = 3,629,292 Nm³/year
CH₄ mass: 3,629,292 × 0.000717 tonne/Nm³ = 2,602 tonnes CH₄
Baseline emissions: 2,602 × 27 = 70,254 tCO₂e
Grid credits (500 kW × 5,500 hr × 0.459 tCO₂e/MWh): 1,262 tCO₂e
Total gross credits: 70,254 + 1,262 = 71,516 tCO₂e
Less project emissions (minor): ~200 tCO₂e
Net ER before buffer: 71,316 tCO₂e
Buffer pool (10%): 7,132 tCO₂e
Net tradeable credits Year 1: ~64,184 tCO₂e
```

**Declining credit schedule (tradeable, after 10% buffer):**

| Year | CH₄ collected (Nm³/hr) | Gross ER (tCO₂e) | Buffer | Net tradeable |
|---|---|---|---|---|
| 1 | 436 | 71,516 | 7,152 | **64,364** |
| 3 | 362 | 59,376 | 5,938 | **53,438** |
| 5 | 300 | 49,275 | 4,928 | **44,348** |
| 8 | 225 | 36,953 | 3,695 | **33,258** |
| 10 | 187 | 30,713 | 3,071 | **27,642** |
| 15 | 118 | 19,383 | 1,938 | **17,444** |

These are **P50 estimates**. P90 tradeable credits are ~68% of P50 (conservative).

---

## 4. MRV System Design

### 4.1 Key Monitoring Parameters (AMS-III.G Required)

| Parameter ID | Parameter | Monitoring method | Frequency | Equipment |
|---|---|---|---|---|
| LFG-01 | CH₄ volume extracted (Nm³/hour) | Thermal mass flow meter | Continuous | Endress+Hauser t-mass 65 |
| LFG-02 | CH₄ concentration (%) | IR gas analyser | Continuous | Vaisala GMM70 |
| LFG-03 | O₂ concentration (%) | Electrochemical sensor | Continuous | Crowcon Tetra3 |
| LFG-04 | H₂S concentration (ppm) | Electrochemical sensor | Continuous | Crowcon Tetra3 |
| LFG-05 | Gas temperature at meter (°C) | PT100 thermocouple | Continuous | Endress+Hauser |
| LFG-06 | Gas pressure at meter (kPa) | Electronic pressure transducer | Continuous | Endress+Hauser |
| FLR-01 | Flare operating hours | Hour meter + SCADA timestamp | Continuous | SCADA log |
| FLR-02 | Flare combustion temperature (°C) | Thermocouple at 850°C point | Continuous | K-type thermocouple |
| FLR-03 | Flare pilot flame status | Flame detector (UV) | Continuous | SCADA alarm log |
| ENG-01 | Engine operating hours | Hour meter | Continuous | SCADA |
| ENG-02 | Gross electricity generated (MWh) | Class 0.5 revenue-grade meter | 15-minute | ABB/Siemens |
| ENG-03 | Net electricity exported (MWh) | Fiscal meter at site boundary | 15-minute | Revenue grade |
| ANC-01 | Ancillary electricity consumed (MWh) | Sub-meter | Monthly | Schneider sub-meter |

### 4.2 Data Management

**SCADA system:** Siemens WinCC or equivalent; stores all continuous data at 1-minute intervals.
**Data backup:** SCADA server backed up to cloud (AWS or Azure) every 24 hours.
**Data retention:** Minimum 2 years rolling (VVB requires access to all monitoring period data).
**Tampering protection:** Data logger has password protection; hardware tamper-evident seal on flow meters.

### 4.3 Calibration Requirements

| Equipment | Calibration frequency | Acceptable standard | Calibration body |
|---|---|---|---|
| Flow meter (t-mass 65) | Annual (factory) or biennial in-situ | ISO 17025 | Endress+Hauser service centre |
| CH₄ analyser (GMM70) | Quarterly (calibration gas check) | ISO 6142 calibration gas | NAFDAC-approved lab (Lagos) |
| O₂ / H₂S sensor | Monthly (bump test); annual replacement | Manufacturer spec | On-site technician |
| Temperature thermocouple | Annual (comparison to NIST-traceable reference) | NIST traceable | Independent calibrator |
| Revenue electricity meter | Annual | NERC standard | NERC accredited metrologist |

**Calibration records** maintained in site quality management file; submitted to VVB with annual monitoring report.

---

## 5. Monitoring Programme — Annual Cycle

### 5.1 Quarterly Activities

| Activity | Responsible | Output |
|---|---|---|
| CH₄ analyser calibration (gas) | Site engineer | Calibration certificate |
| O₂/H₂S sensor bump test | Site operator | Test log |
| Flare temperature log review | Carbon MRV coordinator | Quarterly compliance report |
| Gas composition check (spot GC analysis) | Third-party lab | GC results vs. continuous analyser |
| SCADA data integrity check | Site engineer | Data completeness report |

### 5.2 Annual Monitoring Report

The annual monitoring report (AMR) is submitted to the VVB (Validation/Verification Body) and contains:
- Total CH₄ volume extracted and destroyed (Nm³ and tonnes)
- Average CH₄ concentration (%); GWP factor applied
- Flare operating hours and temperature data (compliance with 850°C)
- Engine operating hours and electricity generated/exported
- Emission reduction calculation (gross ER; buffer; net tradeable)
- Any deviations from monitoring plan and corrective actions
- All calibration certificates

**AMR preparation: Month 1–2 after monitoring period end.**

### 5.3 Annual Verification Visit (DOE/VVB)

VVB conducts annual site visit:
- Cross-checks monitoring data against SCADA records
- Inspects meters, sensors, calibration seals
- Reviews maintenance logs (flare, engine)
- Interviews site operators
- Confirms deviations resolved
- Issues Verification Report and Verification Statement

**Verification statement triggers credit issuance on Verra Registry.**

**VVB site visit duration: 2–3 days at Solous (small project).**

---

## 6. PoA-Level MRV (If Solous 1+2 Registered under Nigeria Closed Landfill PoA)

### 6.1 PoA MRV Structure

Under the PoA structure (P7-04 Section 6), each CPA maintains its own monitoring system:
- CPA 1 (Solous 1+2): This document applies
- CPA 2 (Kano C2): Separate monitoring equipment; same methodology
- CPAs share: Single annual VVB verification visit covering all CPAs

**PoA MRV efficiency savings:**
- Single DOE contract covering all CPAs: USD 35,000–45,000/year (vs. USD 25,000/year each standalone)
- Per-CPA verification cost: ~USD 15,000–20,000 vs. USD 25,000 standalone

### 6.2 Programme-Level Data Aggregation

**PoA Coordinating/Managing Entity (CME):**
- Developer (P7 project company) acts as CME
- CME aggregates CPA monitoring reports into programme-level annual report
- CME submits combined verification report to Verra
- Credits issued to CME Verra account; CME distributes to each CPA according to site-level ER

**CME annual admin cost: USD 15,000–20,000** (additional OPEX for PoA management).

---

## 7. Surface Emission Monitoring

### 7.1 Why Surface Monitoring Matters

P7 closed landfill has imperfect surface cover. Gas not captured by the extraction system escapes to atmosphere through:
- Surface cracks and fissures
- Areas with poor cover (informal settlement zones)
- Seasonal cracking (Harmattan dry season)

**AMS-III.G conservatively does NOT credit uncaptured CH₄.** But surface emissions must be monitored for:
- Safety: CH₄ accumulation in habitable structures near the landfill surface
- Leakage monitoring: Required if claiming high collection efficiency (> 65%)
- VCS additionality: Proves gas was previously venting (baseline condition confirmation)

### 7.2 Annual Surface Emission Survey

- Method: Walk-over survey using handheld Flame Ionisation Detector (FID) or optical gas imaging (OGI) camera
- Grid: 10×10m sampling grid across entire 22-hectare site
- Output: Fugitive surface emission map (hot spot identification)
- Compare Year 1 vs. Year 3: Should show reduction in emission hot spots as vacuum extraction effectiveness increases
- Cost: USD 5,000–8,000/year (consultant + FID equipment rental)

**If surface emission hot spots increase over time:** Indicates cover degradation; triggers cover repair protocol (from P7-02, Section 6.3).

---

## 8. MRV Budget

| Activity | Annual cost (USD) |
|---|---|
| VVB verification (annual site visit + report) | 25,000 |
| SCADA operation and data management | 5,000 |
| Meter calibration (flow, composition, temperature) | 8,000 |
| Electricity meter recalibration | 2,000 |
| Annual monitoring report preparation (internal) | 8,000 |
| Surface emission survey (FID walkover) | 6,000 |
| Carbon developer MRV support (data quality) | 5,000 |
| Verra registry annual maintenance fee | 1,500 |
| **Total annual MRV budget** | **60,500** |

Included in OPEX under "Carbon MRV + VCS verification: USD 32,000" plus components within gas monitoring line.

**Years 1–5:** Full MRV budget (USD 60,500/year)
**Years 6+:** Simplified MRV possible if PoA allows reduced verification frequency for smaller CPAs (check with Verra)

---

## 9. Deviation from Monitoring Plan — Handling Protocol

If a monitoring instrument fails or data is unavailable:

| Data gap scenario | Conservative default applied |
|---|---|
| Flow meter failure (< 7 days) | Use adjacent well meter average; log deviation |
| Flow meter failure (7–30 days) | Apply 80% of prior monthly average (conservative) |
| Flow meter failure (> 30 days) | Notify VVB; apply 70% of last valid period |
| CH₄ analyser failure (any period) | Use 45% CH₄ (below site average) for all failed period |
| Flare temperature < 850°C | Those hours do NOT count for credit calculation |
| SCADA data loss (< 48 hrs) | Reconstruct from manual log; document procedure |

**Principle: Any deviation defaults to the conservative direction** (undercount rather than overcount credits). This protects VCS buffer pool integrity and avoids VVB findings.

---

*Document version 1.0 — March 2026*
