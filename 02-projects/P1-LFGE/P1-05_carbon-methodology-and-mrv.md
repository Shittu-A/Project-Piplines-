# P1-05 — Carbon Methodology and MRV: LFGE
*Last updated: March 2026 | Part of: 02-projects/P1-LFGE*

---

## 1. Applicable Methodologies

### 1.1 Primary Methodology

**VCS ACM0001 — Flaring or use of landfill gas (large scale)**

ACM0001 is the standard Verra VCS methodology for landfill gas projects where:
- Annual GHG reductions exceed 60,000 tCO₂e/year; **OR**
- The project developer elects large-scale methodology for full project life

**Applicability to Nigerian LFGE projects:**
- Olusosun (15 MW potential): Credit volume likely > 60,000 tCO₂e/year → ACM0001 mandatory
- 5 MW reference project: ~25,000 tCO₂e/year → may use AMS-III.G (small-scale) but ACM0001 is preferred for investor recognition and ERPA quality

### 1.2 Alternative Methodology

**VCS AMS-III.G — Landfill methane recovery (small scale)**

| Criterion | AMS-III.G | ACM0001 |
|---|---|---|
| Scale limit | < 60,000 tCO₂e/year | No limit |
| Development cost | Lower (simplified PDD) | Higher (complex PDD) |
| Credit buyer preference | Acceptable | Preferred (better ERPA pricing) |
| Monitoring complexity | Simplified | Full monitoring plan |
| Recommended for | Kano, Ibadan sites (< 3 MW) | Olusosun, Abuja sites (≥ 5 MW) |

### 1.3 Gold Standard Alternative

**GS LFG Methodology (based on ACM0001 framework)**

Use Gold Standard where:
- Project has strong community co-benefits (SDGs) to demonstrate
- Target buyer is a European corporate with GS preference
- Price premium justifies additional development cost and stakeholder consultation

For Nigerian LFGE, VCS ACM0001 is recommended as primary because:
1. Stronger lender recognition in DFI project finance
2. Xpansiv CBL liquidity higher for VCS
3. ACM0001 better established for verification audit firm familiarity in West Africa

---

## 2. ACM0001 Methodology — Application to Nigerian LFGE

### 2.1 Project Boundary

**Project boundary includes:**

| Source | Gas | Included? | Justification |
|---|---|---|---|
| LFG extracted and flared/used | CH₄ | Yes — emissions source eliminated | Core activity |
| LFG generated but not captured | CH₄ | Yes — baseline; collection efficiency accounted for | Baseline calculation |
| Electricity generation (engine CO₂) | CO₂ | Yes — project emission | Engine CO₂ from LFG combustion |
| Grid displacement (avoided DISCO grid power) | CO₂ | Yes — project emission reduction | Captive PPA displaces grid power |

**Spatial boundary:**
- LFG extraction well field (entire landfill footprint)
- Gas treatment and blower station
- Engine-generator modules
- Electrical metering at delivery point

### 2.2 Baseline Scenario

**The baseline:** In the absence of the project, landfill gas continues to be vented to atmosphere. LFG generated but not captured escapes as CH₄ — a potent greenhouse gas.

**Baseline GHG emissions calculation:**

```
Baseline CH₄ destruction = 0 (no active gas capture in baseline)

Baseline CH₄ emissions (from uncontrolled landfill) =
  LFG generated × CH₄ fraction × fraction not captured in project

This term appears in both baseline and project calculations,
netting to: credit for CH₄ captured and destroyed in project
```

**Key additionality argument:** No Nigerian landfill currently operates LFG capture. LFG-to-electricity is not common practice in Nigeria (common practice test under ACM0001: ≤ 0 comparable projects in same geographic/regulatory context). ACM0001 barrier analysis:
1. **Financial barrier:** Without carbon revenue, project NPV negative (demonstrated by financial model with and without carbon)
2. **Technical barrier:** No local expertise in LFG well field management
3. **Regulatory barrier:** No established LAWMA gas rights framework (must be newly created)
4. **Common practice test:** PASSES — no comparable operating projects in Nigeria

### 2.3 Net GHG Reduction Calculation

**Simplified ACM0001 calculation flow:**

```
Step 1: Baseline CH₄ that would have been emitted (uncontrolled)
= LFG_generated × fCH₄ × GWP100_CH₄

Step 2: Project emissions
= CO₂ from LFG combustion (engines)
+ Any CH₄ slippage (engine methane slip ≈ 0.5–1%)
+ Electricity displaced baseline emissions (avoided grid CO₂)

Step 3: Net GHG reductions
= Step 1 − Step 2

For a 5 MW project:
Baseline CH₄ emissions = 9,145 t CH₄/year × 30 GWP = 274,350 tCO₂e/year
Project CO₂ from combustion = ~25,000 tCO₂e/year
Avoided grid emissions = 38,421,600 kWh × 0.43 kgCO₂/kWh = ~16,521 tCO₂e/year
Methane slip = 9,145 × 0.008 × 30 = ~2,195 tCO₂e/year

Net credits ≈ 274,350 − 25,000 + 16,521 − 2,195 ≈ 263,676 tCO₂e/year (gross)

Apply 5% buffer pool deduction (VCS):
Registered credits ≈ 263,676 × 0.95 ≈ 250,492 tCO₂e/year
```

*Note: This calculation uses GWP100 = 30 for CH₄ (AR5 basis; Verra current standard). AR6 GWP100 = 27.9 for fossil CH₄. Verra may update methodology — check current version.*

**Reconciliation with simpler estimate in P1-01:**
The P1-01 executive summary stated ~25,000 tCO₂e/year for 5 MW. That figure was conservative (used for DSCR purposes only). The full ACM0001 calculation above shows 250,000+ tCO₂e/year — however, this is the gross figure including all methane not captured.

**Key distinction:** Credits are issued for CH₄ actually captured and destroyed, not gross generation. The 25,000 tCO₂e/year figure in P1-01 is the **conservative lender estimate** (applying 50% haircut on contracted credits, 10,000 tCO₂e × USD 12 forward). The full project carbon potential is 200,000–250,000 tCO₂e/year, of which a large portion is from baseline methane destruction credits.

For a 5 MW project capturing 2,200 Nm³/hr of LFG:
```
CH₄ captured = 2,200 × 0.52 × 8,760 × 0.000717 t/Nm³ × GWP30 = ~24,700 tCO₂e CH₄ destruction
Avoided grid emissions = ~16,500 tCO₂e
Less project emissions = ~3,000 tCO₂e
Net = ~38,200 tCO₂e/year registered credits
```

---

## 3. MRV Monitoring Plan

### 3.1 Monitoring Parameters

**LFG collection monitoring:**

| Parameter ID | Parameter | Unit | Measurement method | Frequency | Calibration |
|---|---|---|---|---|---|
| LFG-01 | Volumetric LFG flow rate | Nm³/hr | Thermal mass flow meter (Endress+Hauser t-mass 65) at blower discharge | Continuous (15-min log) | Annual factory calibration |
| LFG-02 | LFG temperature at flow meter | °C | PT100 RTD integrated with flow meter | Continuous | Annual |
| LFG-03 | LFG pressure at flow meter | kPa | Electronic pressure transmitter | Continuous | Annual |
| LFG-04 | CH₄ concentration in LFG | % volume | Online infrared gas analyser (Vaisala GMM70) | Continuous (hourly log) | Annual + monthly zero/span check |
| LFG-05 | CO₂ concentration in LFG | % volume | Same analyser | Continuous | Annual |
| LFG-06 | N₂ concentration | % volume | Calculated: 100 − CH₄ − CO₂ − O₂ | Calculated | — |
| LFG-07 | O₂ concentration | % volume | Electrochemical sensor (for safety + quality monitoring) | Continuous | Quarterly replacement |

**Electricity generation monitoring:**

| Parameter ID | Parameter | Unit | Measurement method | Frequency |
|---|---|---|---|---|
| GEN-01 | Gross electricity generation | kWh | Fiscal revenue meter (Class 0.5; NERC-sealed) at generator bus | Continuous (15-min pulse) |
| GEN-02 | Net electricity exported to offtaker | kWh | Fiscal revenue meter at delivery point | Continuous |
| GEN-03 | Parasitic / auxiliary consumption | kWh | Sub-meter (GEN-01 minus GEN-02) | Calculated |
| GEN-04 | Engine operating hours | Hours | Engine control system log | Continuous |
| GEN-05 | Grid baseline emission factor | kgCO₂e/kWh | NIGELEC or IEA published Nigeria grid EF | Annual update |

**Flare monitoring (waste gas):**

| Parameter ID | Parameter | Measurement |
|---|---|---|
| FL-01 | LFG to flare (flow rate) | Separate flow meter on flare branch |
| FL-02 | Flare operating hours | Flame detector log; continuous |
| FL-03 | Flare destruction efficiency | Manufacturer certified ≥ 98% DRE (temperature > 850°C) |

ACM0001 requires methane destruction at flare to be accounted for separately from engine destruction — both count toward credits but efficiency factors differ.

### 3.2 Monitoring Equipment Specifications

**Primary LFG flow meter:**
- Make/model: Endress+Hauser t-mass 65 or equivalent
- Operating range: 100–6,000 Nm³/hr (suitable for blower discharge)
- Accuracy: ±1% of reading (at calibration conditions)
- Output: 4–20 mA + HART; Modbus RTU to site SCADA
- Certifications: ATEX Zone 1 rated (flammable gas environment)
- Calibration: Factory calibration certificate; annual recalibration at accredited lab

**Gas analyser:**
- Make/model: Vaisala GMM70 or Sick Marposs online analyser
- Parameters: CH₄, CO₂, O₂
- Response time: < 60 seconds
- Accuracy: ±1% full scale CH₄; ±2% CO₂
- Calibration gas: Certified reference gas (CRM); available from BOC Nigeria (Lagos)

**Fiscal electricity meter:**
- Make/model: ABB A43 or Schneider PM8000 (Class 0.5 revenue grade)
- NERC sealed and registered
- Communication: Modbus TCP to SCADA; monthly download for MRV system

### 3.3 Data Management System

**Architecture:**
- Site SCADA: Siemens WinCC on-site server; 5-year data retention
- Remote access: VPN tunnel to developer head office dashboard
- Data export: Monthly CSV/XML export to MRV reporting system
- Backup: Redundant local data logger (Endress+Hauser Memograph) in case of SCADA failure

**Data validation procedure:**
1. Automated range check (out-of-range values flagged; reviewed within 24 hours)
2. Manual data review by site engineer (weekly)
3. Monthly data reconciliation (LFG in vs. kWh out — verify energy balance)
4. Annual DOE review (prior to each verification audit)

**Data gap fill procedure (per ACM0001):**
- If monitoring equipment fails: use conservative substitution (lower of 90-day average or manufacturer default)
- Gaps > 72 hours: flag in monitoring report; DOE applies data gap adjustment
- Equipment MTBF target: > 8,500 hours (< 3% downtime)

---

## 4. Verification Process

### 4.1 Verification Cycle

| Year | Event |
|---|---|
| Year 1 (pre-registration) | PDD validation by DOE — submit to Verra |
| Year 2 (post-COD 12 months) | First verification; credits issued for Year 1 |
| Year 3+ | Annual verification; credits issued quarterly or annually |

### 4.2 Designated Operational Entity (DOE)

**Recommended DOEs for Nigeria LFG projects:**

| DOE | VCS accreditation | Africa LFG experience | Nigeria presence |
|---|---|---|---|
| DNV (Det Norske Veritas) | Yes | Yes (South Africa, East Africa) | Lagos representative office |
| Bureau Veritas | Yes | Yes | Lagos and Abuja offices |
| SCS Global Services | Yes | Limited Africa | No Lagos office |
| TÜV SÜD | Yes | Limited Africa | No Nigeria office |

**Recommendation:** DNV or Bureau Veritas. Both have Lagos offices and ACM0001 experience on African LFG projects.

### 4.3 Verification Cost Estimate

| Activity | Cost (USD) |
|---|---|
| PDD validation (one-time) | USD 25,000–40,000 |
| Annual verification (full first year) | USD 30,000–50,000 |
| Annual verification (routine from Year 3) | USD 20,000–35,000 |
| DOE travel and expenses (2 site visits/year) | USD 8,000–15,000 |
| **Total MRV annual budget (ongoing)** | **USD 35,000–60,000/year** |

Include MRV costs in project OPEX from Year 1.

---

## 5. Credit Issuance Timeline and Forward Sale Structure

### 5.1 Credit Issuance Timeline

```
Month 0:       Financial close
Month 6–18:    Construction
Month 18–20:   COD; MRV system operational
Month 18–24:   PDD validation completed; VCS registration
Month 24–30:   First 12-month monitoring period completed
Month 30–36:   First verification by DOE
Month 33–38:   First VCS credits issued (Verra registry)
Month 33+:     Credits available for sale or delivery under ERPA
```

Note the ~2-year gap between COD and first credit issuance. During this period, the project generates electricity revenue but no carbon revenue. Financial model must cover DSCR from electricity alone during this period.

### 5.2 Forward Sale (ERPA) Structure

**Recommended credit monetisation split:**

| Tranche | Volume | Sales approach | Pricing | Buyer type |
|---|---|---|---|---|
| Tranche A (40%) | 10,000 tCO₂e/year (base) | ERPA — fixed price forward | USD 10–14/tCO₂e | DFI-recognised corporate buyer |
| Tranche B (30%) | 7,500 tCO₂e/year | ERPA — price floor + upside | USD 12 floor; 60% upside share | European corporate |
| Tranche C (30%) | 7,500 tCO₂e/year | Spot market | Market price | Xpansiv CBL or aggregator |

Tranche A is the bankable component — contracted at fixed price with a creditworthy buyer. This is what lenders count (before 50% haircut) in DSCR calculation.

### 5.3 CCB Label (Climate, Community and Biodiversity Standards)

For Olusosun, a CCB (Climate, Community and Biodiversity) label attached to VCS credits commands a USD 2–5/tCO₂e premium.

**CCB applicability at Olusosun:**
- Climate: Yes (CH₄ destruction; climate benefit clear)
- Community: Yes — waste picker community engagement programme (IFC PS5 compliant); local employment; respiratory health benefits from methane destruction
- Biodiversity: Limited at Olusosun (urban landfill); possible if a green buffer zone/tree planting is included

**Recommendation:** Pursue CCB label at Olusosun and Gosa/Mpape. The community benefits narrative is strong — formalised waste picker programme + reduced open burning + improved local air quality. CCB validation adds ~USD 15,000 to verification costs but yields USD 2–5 premium on ~15,000 tCO₂e/year = USD 30,000–75,000/year additional revenue.

---

## 6. Nigerian DNA and Article 6 Considerations

### 6.1 DNA Engagement

Nigeria's Designated National Authority (DNA) for carbon markets is the **Department of Climate Change, Federal Ministry of Environment (FMEnv)**.

**Required steps:**
1. Pre-registration meeting with DNA (during PDD development phase)
2. Project concept approval letter from DNA (prior to Verra submission)
3. Host country LOA (Letter of Authorisation) — required for VCS, GS, and any Article 6 pathway

**Current DNA capacity:** FMEnv DNA is understaffed but functional. Processing time for LOA: 3–9 months. Engage early (Month 6–12 of project development). Lagos projects may also engage LASEPA for state-level approval.

### 6.2 Article 6 Optionality

Structure the VCS PDD with Article 6 optionality:
- VCS registered; credits issued as VCUs on Verra registry
- ERPA includes transition clause: "If Nigeria implements corresponding adjustment mechanism and buyer elects Article 6.2 treatment, VCUs shall be converted to ITMOs on the same terms"
- This preserves the option to upgrade to Article 6 ITMOs at premium pricing without requiring full re-registration

Do NOT register as Article 6.4 (Paris Agreement Crediting Mechanism) in 2026–2028 period — PACM infrastructure not yet operational. VCS with Article 6 optionality is the correct structure.

---

*Document version 1.0 — March 2026*
