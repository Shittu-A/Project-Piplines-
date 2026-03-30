# 04-02 — Verra VCS Methodology Guide
*Last updated: March 2026 | Part of: 04-carbon series*
*Depends on: 01-03*

---

## 1. Overview of Verra VCS

Verra's Verified Carbon Standard (VCS) is the world's most widely used voluntary carbon crediting standard. It issues Verified Carbon Units (VCUs) — each VCU = 1 tonne of CO₂e avoided or removed. VCUs are listed on the Verra registry (registry.verra.org) and traded on voluntary carbon markets.

**Key facts:**
- Over 1,900 certified projects globally
- Over 900 million VCUs issued to date
- Methodologies cover agriculture, forestry, energy, waste, buildings, transport
- Projects can add the CCB (Climate, Community and Biodiversity) label for co-benefit certification
- All VCS projects are publicly disclosed on the registry — full transparency

---

## 2. Applicable Methodologies for This Pipeline

### 2.1 ACM0001 — Flaring or Use of Landfill Gas (Large-Scale)

**Applicable to:** P1 (LFGE), P2 (LFG to RNG), P3 (LFG Transport), P7 (Closed Landfill) — where emissions exceed 60,000 tCO₂e/year

**Scope:** Captures and destroys or utilises methane from municipal solid waste landfills. The project activity involves collection of LFG and its flaring, combustion in engines, or upgrading to biomethane.

**Baseline scenario:** Landfill gas is vented to atmosphere without capture (or flared with no energy recovery — P7 upgrade scenario).

**Additionality:**
- Investment analysis: Project is not financially viable without carbon revenue (must be demonstrated using Verra's combined tool — Tool for the Demonstration and Assessment of Additionality)
- Common practice: No operating LFG-to-energy projects in Nigeria — passes easily

**Emission reductions calculated as:**
```
ER = Baseline Emissions − Project Emissions − Leakage

Baseline Emissions = CH₄_collected × (1/Destruction_Efficiency) × GWP_CH4
                   + (Uncolllected_CH4 in absence of project)

Project Emissions = Fuel consumption for project operation × EF
                  + Any CH4 slip from engine or upgrader
```

**Key monitoring requirements:**
- Gas flow metering at each extraction well header (or at blower station)
- Gas composition analyser (continuous or grab samples per schedule): CH₄%, CO₂%, O₂%
- Gas destruction/utilisation volume (engine runtime × gas input rate, or flow metered at engine inlet)
- Electricity meter (for P1) calibrated annually
- Biomethane output meter (for P2)
- Ambient temperature and pressure (for gas volume normalisation)
- Monitoring frequency: continuous gas flow; weekly/monthly gas composition; annual gas well survey

**Verification cycle:** Annual verification recommended; minimum every 5 years (annual preferred for consistent credit issuance)

**Typical Nigerian project parameters:**
- H₂S content in Nigerian LFG: 50–300 ppm — note for equipment selection
- Siloxane content: Low-moderate; higher at sites co-disposing industrial waste
- Gas collection efficiency: 40–65% for semi-engineered sites; 60–80% for better-managed sites
- Apply 40–50% collection efficiency for Nigerian conditions in PDD baseline; adjust upward post-installation

---

### 2.2 AMS-III.G — Landfill Methane Capture and Destruction (Small-Scale)

**Applicable to:** P1, P2, P3, P7 where project emissions ≤ 60,000 tCO₂e/year

**Key difference from ACM0001:** Simplified monitoring and reporting requirements; lower transaction costs; applicability ceiling of 60,000 tCO₂e/year. Many Nigerian landfill sites will fall within this threshold (particularly P7 closed sites and smaller active sites).

**Bundling/PoA:** Strongly recommended — multiple small-scale landfill projects bundled under a PoA using AMS-III.G reduces per-project transaction cost dramatically.

**Additionality:** Uses simplified additionality approach for small-scale CDM/VCS projects — generally easier to demonstrate than large-scale tool.

---

### 2.3 AMS-I.D — Grid-Connected Renewable Electricity Generation (Small-Scale)

**Applicable to:** P1 (electricity component, if grid-connected and grid emissions factor applies)

**Scope:** Credits avoided grid emissions when the project exports renewable electricity to a grid that otherwise would be served by fossil fuel power plants.

**Baseline:** Grid emission factor (tCO₂e/MWh) — Nigeria's national grid is predominantly gas-fired; grid EF is approximately 0.35–0.45 tCO₂e/MWh (updated annually by UNFCCC/Verra for CDM countries).

**Stacking with AMS-III.G:** A landfill gas project can claim BOTH methane destruction credits (AMS-III.G) AND grid displacement credits (AMS-I.D) for the electricity generated. The two methodologies address different emission sources and do not double-count.

**For captive PPA (industrial customer, off-grid):** AMS-I.D does not apply (no grid displacement). Methane destruction credits only.

---

### 2.4 AMS-III.H — Methane Recovery in Wastewater Treatment (Small-Scale)

**Applicable to:** P6 (WWTP Biogas Recovery)

**Scope:** Recovery and utilisation of methane from wastewater treatment plant anaerobic digesters, replacing flared or vented biogas.

**Baseline:** Biogas that would otherwise be flared or vented at the WWTP.

**Key parameters:**
- Wastewater flow rate (m³/day)
- COD loading (mg/L) and removal efficiency
- Biogas production rate (Nm³/day) and CH₄ concentration
- Gas destruction/utilisation volume and efficiency

**Applicability condition:** The project must not already have biogas utilisation — it must be a genuine addition of gas capture and use where none previously existed (or where gas was previously wasted).

**Additionality:** Nigerian WWTPs currently do not recover biogas — passes common practice test. Investment analysis must demonstrate that gas recovery equipment is not financially viable without carbon revenue.

---

### 2.5 AMS-III.D — Methane Recovery in Animal/Organic Waste (Small-Scale)

**Applicable to:** P4 (MSW-AD), P5 (Food Waste AD) — specifically the avoided landfill methane from diverted organic waste

**Scope:** Covers projects that prevent organic waste from going to landfill (where it would generate uncontrolled methane) by diverting it to an anaerobic digestion plant. Credits are generated for:
1. Avoided methane from landfill disposal (baseline = waste goes to landfill and decomposes)
2. Biogas utilisation emissions reductions (substituting fossil fuel)

**Baseline:** Waste would have been disposed to landfill (open dump or semi-engineered site) — generating uncontrolled methane.

**Key monitoring requirements:**
- Waste quantity diverted (tonnes/year) — weighed at weighbridge
- Waste composition (VS content, DOC) — sampled quarterly
- Biogas produced (Nm³/year) and CH₄ concentration
- Biogas utilised and efficiency
- Digestate management (does it go back to landfill? If so, leakage calculation required)

**Boundary definition:** The project boundary includes: waste reception, AD process, biogas utilisation, digestate management. Leakage = any emissions from digestate if disposed to landfill.

---

## 3. VCS Project Development Process

### Step 1: Concept Note / Notification (Optional but Recommended)
Submit a short concept note to Verra before PDD development. Verra provides informal feedback on methodology applicability. Cost: free. Timeline: 2–4 weeks for informal response.

### Step 2: PDD Development
Develop the Project Design Document covering:
- Project description and technology
- Application of methodology (step-by-step)
- Baseline scenario description and justification
- Additionality demonstration
- Emission reductions calculation (ex-ante estimate)
- Monitoring plan (parameters, frequency, equipment, data management)
- Stakeholder comments (public disclosure required)

Typical PDD length: 60–120 pages. Timeline: 3–5 months. Cost: USD 30,000–70,000 (consultant fees).

### Step 3: Public Disclosure
PDD is published on the Verra registry for 30-day public comment period. Comments must be addressed in a response document before validation proceeds.

### Step 4: Validation
An accredited VVB (Validation/Verification Body) reviews the PDD, conducts a site visit, interviews project personnel, and reviews supporting documentation. Validation confirms:
- Methodology is correctly applied
- Additionality is adequately demonstrated
- Monitoring plan is feasible and adequate
- Estimated emission reductions are credible

Validation timeline: 3–6 months. Cost: USD 18,000–45,000. VVBs for Nigeria: DNV, Bureau Veritas, SCS Global, TÜV SÜD.

### Step 5: Registration
Verra reviews the validated PDD and registers the project on the registry. Registration triggers the project start date (from which credits can be generated). Timeline: 1–3 months after validation. Verra review fee: USD 1,500–10,000 depending on project type.

### Step 6: Monitoring and Verification (Annual)
- Project team completes monitoring report (12-month period)
- VVB conducts verification (desk review + site visit)
- VVB issues verification report and verification statement
- Verra issues VCUs to the project account on the registry
- Credits available for sale

First verification timeline: 3–5 months after first monitoring period ends.

### Step 7: Credit Issuance and Sale
- VCUs appear in project account on Verra registry
- Transfer VCUs to buyer account on registry
- Buyer "retires" the credits (removes from circulation) and makes GHG claim

---

## 4. CCB Label — Adding Co-Benefits

The Climate, Community and Biodiversity (CCB) Standard can be applied as an add-on to VCS certification. CCB certification:
- Requires documentation of project benefits for local communities (employment, livelihoods, services)
- Requires documentation of biodiversity benefits or safeguards
- Adds a price premium of USD 1–5/tCO₂e depending on buyer demand

**For Nigerian waste methane projects, CCB is particularly strong for:**
- P4 and P5 (MSW-AD, Food Waste AD): Community waste management improvement, reduced disease burden, employment
- P7 (Closed Landfill): Remediation of a legacy environmental problem, improved community safety
- P6 (WWTP): Improved wastewater treatment quality for receiving water bodies

CCB adds 2–4 months to the validation timeline and USD 15,000–30,000 to validation cost. Worthwhile for Gold Standard-comparable pricing on VCS projects.

---

## 5. Key Contacts at Verra

| Department | Contact Route |
|---|---|
| Project Registration | projects@verra.org |
| Methodology Questions | methodology@verra.org |
| Registry and Accounts | registry@verra.org |
| Public Consultation | Via public comment form on registry.verra.org |

*Document version 1.0 — March 2026*
