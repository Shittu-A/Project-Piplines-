# 04-05 — MRV Protocol Template
*Last updated: March 2026 | Part of: 04-carbon series*
*Depends on: 04-02, 04-03*

---

## 1. Purpose

This document is a template MRV (Measurement, Reporting and Verification) protocol for Nigerian waste methane projects. It is adapted for each project at the PDD stage. The MRV protocol defines exactly what is measured, how, by whom, how often, and how data is stored and reported.

A robust MRV system is not just a carbon requirement — it is the foundation of project operational management. The same data that generates carbon credits also demonstrates project performance to lenders and offtakers.

---

## 2. Monitoring Boundary

The monitoring boundary includes all emission sources and sinks within the project's operational control. For all 7 project types, the boundary covers:

| Component | In/Out of Boundary | Reason |
|---|---|---|
| LFG/biogas extraction and collection | IN | Primary emission reduction source |
| Gas treatment equipment | IN | Minor fugitive emissions possible |
| Gas engine / CHP | IN | Project emissions (combustion CO₂, minor CH4 slip) |
| Biomethane upgrading unit | IN | CO₂ venting from upgrader |
| Electricity generation and export | IN | Grid displacement (if applicable) |
| Digestate storage and management | IN (P4, P5) | Potential residual CH₄ from digestate |
| Leachate management | IN | Minor emission source |
| Feedstock transport to site | OUT | Leakage; generally excluded from small-scale |
| Landfill body outside collection area | OUT | Unmonetised emissions; noted as uncaptured fraction |

---

## 3. Monitoring Parameters — LFG Projects (P1, P2, P3, P7)

| Parameter ID | Parameter | Unit | Measurement Device | Frequency | Data Use |
|---|---|---|---|---|---|
| LFG-01 | LFG volume extracted at blower station | Nm³/hour | Thermal mass flow meter or vortex meter | Continuous; data logger | Baseline and project emission calculations |
| LFG-02 | CH₄ concentration in LFG (pre-treatment) | % vol | Portable gas analyser (grab sample) or online analyser | Weekly grab; continuous if online | Methane mass calculation |
| LFG-03 | CO₂ concentration in LFG | % vol | Same as LFG-02 | Same | Gas composition confirmation |
| LFG-04 | H₂S concentration in LFG | ppm | Portable H₂S analyser | Weekly | Equipment protection; monitoring note |
| LFG-05 | Gas temperature at flow meter | °C | Temperature sensor (integral to flow meter) | Continuous | Volume normalisation |
| LFG-06 | Gas pressure at flow meter | kPa | Pressure sensor | Continuous | Volume normalisation |
| LFG-07 | Gas engine runtime | hours | Engine control panel logger | Continuous | Utilisation confirmation |
| LFG-08 | Gas engine gas input volume | Nm³ | Engine inlet flow meter | Continuous | Cross-check with LFG-01 |
| LFG-09 | Electricity generated (gross) | kWh | Revenue-grade kwh meter (fiscal) | Continuous; monthly read | P1 — grid emission credits |
| LFG-10 | Electricity exported (net) | kWh | Net export meter | Continuous; monthly read | P1 — offtake billing and carbon |
| LFG-11 | Biomethane output volume | Nm³ | Fiscal meter at delivery point | Continuous | P2 — gas sales billing |
| LFG-12 | Biomethane CH₄ purity | % vol | Inline gas quality analyser | Continuous | P2 — quality compliance |
| LFG-13 | Flare operation (if any) | hours | Flare control logger | Continuous | Fallback destruction confirmation |
| LFG-14 | Number of operational extraction wells | count | Well survey log | Quarterly | Collection efficiency tracking |

---

## 4. Monitoring Parameters — AD Projects (P4, P5)

| Parameter ID | Parameter | Unit | Measurement Device | Frequency | Data Use |
|---|---|---|---|---|---|
| AD-01 | Waste input quantity | tonnes/day | Weighbridge (certified) | Each delivery | Waste diversion baseline calculation |
| AD-02 | Waste composition (VS, moisture) | % | Laboratory analysis (representative sample) | Monthly composite | Biogas yield calculation; baseline |
| AD-03 | Biogas produced (at digester output) | Nm³/hour | Gas flow meter | Continuous | Credit calculation |
| AD-04 | CH₄ concentration in biogas | % vol | Online CH₄ analyser or weekly grab | Weekly (minimum) | CH₄ mass calculation |
| AD-05 | Biogas input to engine | Nm³ | Engine inlet flow meter | Continuous | Cross-check with AD-03 |
| AD-06 | Gas engine electricity output | kWh | Fiscal electricity meter | Continuous | Energy revenue; carbon calculation |
| AD-07 | Digestate volume produced | m³/day | Flow meter or calculated | Daily | Leakage assessment |
| AD-08 | Digestate volatile solids | % | Laboratory | Monthly | Residual methane potential of digestate |
| AD-09 | Digestate disposal method | categorical | Delivery records | Each disposal | Leakage calculation (if landfilled) |
| AD-10 | Digester temperature | °C | Temperature probe (per digester) | Continuous | Process control; mesophilic confirmation |
| AD-11 | Digester gas pressure | mbar | Pressure sensor | Continuous | Safety and flow monitoring |

---

## 5. Monitoring Parameters — WWTP Biogas (P6)

| Parameter ID | Parameter | Unit | Measurement Device | Frequency | Data Use |
|---|---|---|---|---|---|
| WW-01 | Biogas produced at digester | Nm³/hour | Gas flow meter | Continuous | Credit calculation |
| WW-02 | CH₄ concentration in biogas | % vol | Online analyser | Weekly grab minimum | CH₄ mass |
| WW-03 | Biogas utilised (engine or flare) | Nm³ | Engine inlet + flare flow meters | Continuous | Utilisation efficiency |
| WW-04 | Electricity generated | kWh | Fiscal meter | Continuous | Self-consumption and export |
| WW-05 | Wastewater inflow to plant | m³/day | Inlet flow meter | Continuous | Sludge production estimate |
| WW-06 | Sludge processed in digesters | tonnes DS/day | Sludge flow meter or calculated | Daily | Gas yield cross-check |
| WW-07 | Digester temperature | °C | Temperature probe | Continuous | Process control |
| WW-08 | Co-digestion input (if applicable) | tonnes/day | Weighbridge | Each delivery | Additional feedstock tracking |

---

## 6. Measurement Equipment Specifications

### 6.1 Gas Flow Meters

**Required for:** All primary gas flow measurement points (blower station output, engine inlet, biomethane delivery point)

**Type:** Thermal mass flow meter (preferred for biogas — not affected by composition variation) or vortex flow meter with temperature and pressure compensation

**Accuracy:** ±1–2% of reading across the measurement range

**Calibration:** Annual calibration by accredited calibration laboratory; calibration certificate to be retained for verification

**Data logging:** Electronic data logger with minimum 1-hour resolution; data stored locally and backed up remotely

**Supplier examples:** Endress+Hauser (Proline series), ABB, Siemens, FCI (Fluid Components International)

### 6.2 Gas Analysers

**Required for:** CH₄ and CO₂ measurement in raw LFG/biogas and in biomethane output

**Type:** Infrared (NDIR) for CH₄ and CO₂; electrochemical for H₂S; paramagnetic for O₂

**Accuracy:** ±0.5% vol for CH₄ and CO₂; ±2 ppm for H₂S

**Calibration:** Monthly zero and span calibration using calibrated reference gas; quarterly full calibration

**Data logging:** Continuous logging; linked to SCADA system

**Supplier examples:** Vaisala, Servomex, Perma Pure, Biogas Instruments (specialist biogas analysers)

### 6.3 Electricity Meters (Fiscal Grade)

**Required for:** All electricity metering used for offtake billing and carbon accounting

**Standard:** IEC 62053-21 or equivalent; accuracy class 0.5S or better

**Calibration:** Annual calibration by NEMSA (Nigerian Electricity Management Services Agency) certified laboratory or accredited international lab

**Data logging:** Electronic; tamper-evident; connected to SCADA

### 6.4 Weighbridges (AD Projects)

**Required for:** Waste and digestate weighing at AD plant gates

**Capacity:** Match to maximum vehicle load (typically 30–50 tonne axle capacity)

**Accuracy:** ±20 kg or better (OIML Class III minimum)

**Calibration:** Bi-annual calibration; annual certification by weights and measures authority

**Data logging:** Computerised weighing system; printout and electronic record for each transaction

---

## 7. Data Management System

### 7.1 Data Recording

All monitoring data shall be:
- Logged electronically (no manual transcription as the primary record)
- Timestamped with UTC time
- Backed up to offsite storage within 24 hours
- Retained for minimum 10 years (or project lifetime, whichever is longer)

### 7.2 Data Quality Control

- Automated range checks: flag values outside expected range for human review within 24 hours
- Calibration records linked to data records: any data recorded during or after a failed calibration is flagged
- Missing data protocol: if monitoring equipment fails, apply conservative default values per methodology (typically the 90th percentile of historical data or a methodology-specified default)
- Quarterly data review: project team reviews all monitoring data; investigates anomalies; prepares quarterly QA/QC log

### 7.3 Annual Monitoring Report

Prepared by project team annually, covering:
- Summary of monitoring period (12 months)
- Equipment calibration records
- Data quality summary (completeness %, anomalies and resolutions)
- Gas generation and utilisation summary
- Emission reduction calculation (detailed, step-by-step per methodology)
- Any deviations from approved monitoring plan and justification
- Supporting documents (calibration certificates, weighbridge records, laboratory reports)

---

## 8. Verification Process

### 8.1 Scope of Verification

The VVB (Validation/Verification Body) verifies:
1. **Accuracy of monitoring data:** Are the monitoring instruments calibrated? Are data records complete and consistent?
2. **Correct application of methodology:** Are emission reductions calculated correctly?
3. **Ongoing compliance with PDD:** Is the project operating as described?
4. **Additionality confirmation:** Are there any changes that affect the additionality determination?

### 8.2 Verification Site Visit

Annual on-site verification visit by VVB team (typically 2–3 personnel, 2–3 days on site):
- Inspect monitoring equipment; check calibration certificates
- Interview project operations staff
- Review data management system
- Physical inspection of gas collection infrastructure
- Review community engagement records (GS projects)

### 8.3 Verification Timeline and Budget

| Activity | Timeline | Cost (USD) |
|---|---|---|
| Monitoring report preparation | 4–6 weeks post-monitoring period | Internal cost: USD 8,000–20,000 |
| VVB engagement and scheduling | 2–4 weeks | — |
| VVB site visit | 2–3 days | — |
| VVB verification report | 4–8 weeks post-visit | USD 15,000–35,000 |
| Verra/GS credit issuance | 2–4 weeks after verification report | USD 500–3,000 registry fee |
| **Total annual verification cost** | **~3–4 months cycle** | **USD 24,000–58,000** |

---

## 9. MRV Budget Summary

Include the following in the project OPEX tab (see `03-03_opex-benchmarks.md`):

| Item | Annual Budget (USD) |
|---|---|
| Monitoring equipment maintenance and calibration | 5,000–15,000 |
| Data management system and backup | 2,000–5,000 |
| Annual monitoring report preparation | 8,000–20,000 |
| Annual VVB verification fee | 15,000–35,000 |
| Registry fees (Verra or GS) | 500–3,000 |
| DNA engagement and reporting | 2,000–5,000 |
| **Total MRV Budget** | **USD 32,500–83,000** |
| **Base case model input** | **USD 50,000/year** |

*Document version 1.0 — March 2026*
