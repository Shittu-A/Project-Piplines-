# P4-03 — Feedstock and Resource Assessment: MSW-AD
*Last updated: March 2026 | Part of: 02-projects/P4-MSW-AD*

---

## 1. Feedstock Characterisation

### 1.1 Nigerian MSW Composition

MSW composition determines: (a) what fraction is digestible; (b) biogas yield; (c) digestate quality. Nigerian MSW differs significantly from European MSW — this has both positive and negative implications for MSW-AD.

**Typical Lagos MSW composition by weight (wet basis):**

| Component | % by weight | Digestible? | Notes |
|---|---|---|---|
| Food waste (cooked + raw) | 35–45% | Yes | High biogas yield; high moisture |
| Market organic waste (produce, vegetal) | 15–25% | Yes | Very high biogas yield |
| Garden/yard waste | 3–8% | Yes (slowly) | Lignocellulosic; lower yield |
| Paper and cardboard | 5–10% | Partially | Cellulosic; lower yield than food |
| Plastics (all types) | 8–15% | No | MBT removes most |
| Textiles | 2–5% | No | Removed in MBT |
| Glass | 1–3% | No | Heavy; removed |
| Metals | 1–3% | No | Removed by magnetic separator |
| Rubber/leather | 1–2% | No | Removed |
| Inerts/fines (< 10mm) | 5–10% | Partially (organic fraction in fines) | Pass through trommel into OFMSW |
| **Total organic fraction (OFMSW)** | **58–70%** | **Yes** | Post-MBT target fraction |

**Key differences from European MSW:**
- Higher organic/food fraction: 58–70% vs. 30–45% in Europe
- Lower paper fraction: 5–10% vs. 15–25% in Europe
- Similar plastics fraction: 8–15%
- Higher moisture content: 50–65% vs. 30–45% (due to fresh food waste, tropical climate)

High organic content and moisture: positive for AD biogas yield. Negative: high reject fraction (plastics, inerts) requires large MBT capacity.

### 1.2 Seasonal Variation

Nigerian MSW composition varies by season and location:
- **Rainy season (April–October):** Higher vegetable/produce fraction; higher moisture content; slightly higher biogas yield/tonne
- **Harmattan (November–March):** Drier waste; lower moisture; biogas yield per tonne slightly lower
- **Ramadan:** Reduced food consumption in northern Nigeria → lower organic fraction during Ramadan period (Kano site)
- **Market days / festivals:** Spike in market waste generation; oversized loads at AD facility

**Design accommodation:**
- Biogas storage (6-hour buffer at minimum; 24-hour preferred)
- Digester capacity sized to handle 110% of average daily load
- Reject landfill agreement for peak reject periods

---

## 2. Biochemical Methane Potential (BMP) Testing

### 2.1 Why BMP Testing is Required

Biogas yield (Nm³/tonne OFMSW) is site-specific. Published values range from 70–200 Nm³/tonne depending on feedstock quality. A ±30% error in biogas yield assumption changes project economics significantly.

**BMP testing determines:**
- Maximum achievable biogas yield (Nm³ CH₄/kg VS) for the specific waste
- Optimal retention time (HRT) for maximum yield
- CH₄ content of biogas
- Inhibitory compounds (NH₃, H₂S) at expected concentrations

### 2.2 BMP Test Protocol

**Sample collection:**
- Collect representative MSW samples at target site(s)
- Sample over 2–4 weeks; different seasons preferred
- Sample locations: LAWMA collection vehicles (representative of served area); market waste separately
- Sample size: Minimum 200 kg per batch; triplicate subsamples

**BMP test procedure (ISO 11734 or VDI 4630):**
1. Manual sort sample to isolate OFMSW (simulate MBT process)
2. Characterise OFMSW: moisture content, volatile solids (VS), total solids (TS), elemental analysis (C, N, P, K, heavy metals)
3. Inoculate in standard BMP test vessels with sewage sludge inoculant (1:1 VS ratio)
4. Incubate at 37°C (mesophilic) for 30 days
5. Measure daily biogas production + CH₄ content (by GC or methane sensor)
6. Calculate: Nm³ CH₄/kg VS added; Nm³ biogas/tonne OFMSW

**Recommended laboratory:**
- No accredited BMP lab exists in Nigeria (as of 2026)
- Send samples to: University of KwaZulu-Natal Biogas Lab (South Africa); WUR (Netherlands); or DBFZ (Germany)
- Alternative: Engage Weltec Biopower or BioConstruct who will conduct BMP testing as part of their feasibility engagement

**BMP test timeline:** 2–3 months (sample collection + shipping + testing + reporting)

**BMP test cost:** USD 15,000–30,000 (lab fees + sample transport + consultant review)

### 2.3 Indicative BMP Results for Nigerian MSW

Based on published literature for comparable tropical developing country MSW:

| Waste type | VS content (% TS) | BMP (Nm³ CH₄/kg VS) | Nm³ biogas/tonne wet waste |
|---|---|---|---|
| Nigerian mixed food waste | 90–95% | 0.45–0.65 | 100–150 |
| Market vegetable waste | 85–92% | 0.35–0.55 | 80–120 |
| Mixed OFMSW (MBT output) | 78–85% | 0.30–0.45 | 90–130 |
| Paper fraction | 80–90% | 0.25–0.40 | 50–80 |
| **Conservative design basis** | **80%** | **0.35** | **100 Nm³/t OFMSW** |

**Financial model uses 100 Nm³/tonne OFMSW.** Well-optimised plant with good MBT may achieve 120–140 Nm³/tonne. Conservative assumption protects DSCR.

---

## 3. Waste Supply Assessment

### 3.1 Waste Supply Model

Unlike LFG (where gas generates itself from existing waste), MSW-AD requires a continuous supply of fresh waste. Feedstock security is critical — an AD plant without guaranteed waste supply generates no revenue.

**Waste supply model:**

```
Step 1: Catchment population
  Agbara reference: Lagos peri-urban zone; ~800,000 people catchment

Step 2: Per-capita generation rate
  Lagos: 0.55 kg/person/day (urban; lower than OECD; higher than rural)

Step 3: Formal collection rate
  Lagos formal collection: 55–65% of generated waste (remainder uncollected or informal)

Step 4: Waste available to facility
  800,000 × 0.55 kg × 60% formal collection = 264,000 kg/day = 264 t/day from municipal collection

Step 5: Add commercial/industrial waste
  Industrial estate organic waste: 100–200 t/day additional
  Market waste (Mile 12, Oshodi area): 50–100 t/day additional

Step 6: Total available to facility
  264 + 150 (avg commercial) = ~414 t/day
  Target: 500 t/day → requires broader catchment or additional commercial contracts
```

### 3.2 Waste Supply Agreement (WSA) Requirements

The WSA with LAWMA (or OSWMA) must guarantee:

| Term | Requirement | Rationale |
|---|---|---|
| Minimum annual tonnage | 80% of design capacity (400 t/day for 500 t/day plant) | DSCR floor requires minimum biogas input |
| Waste specification | OFMSW fraction ≥ 55% of total delivered; TS 10–25% | Below specification → lower biogas yield → revenue shortfall |
| Delivery schedule | 24/7 delivery with max 4-hour gap | Continuous digester feed required |
| Heavy metal limits | Hg < 1 mg/kg, Cd < 0.7 mg/kg, Pb < 45 mg/kg (per EU Compost Standards as proxy) | Digestate quality for agricultural use |
| Price escalation | Gate fee adjusts with NGN CPI annually (max 15%) | OPEX inflation coverage |
| Deficiency payment | If delivered < 80% minimum in any month, authority pays deficiency payment | Protects revenue floor |
| Term | 20 years minimum | Matches project debt tenor |

### 3.3 Waste Supply Diversification

For bankability, the financial model must demonstrate the plant can operate at DSCR ≥ 1.30x with:
- LAWMA supply at 80% minimum AND
- Commercial/industrial waste as top-up source

Do not rely on a single waste authority for 100% of supply. Structure:
- 60% LAWMA/OSWMA municipal waste (gate fee NGN 5,000/t)
- 25% commercial food establishments (markets, restaurants; gate fee NGN 10,000/t)
- 15% industrial organic waste (breweries, food processors; gate fee NGN 15,000/t)

Mixed supply reduces concentration risk and improves overall gate fee average.

---

## 4. Biogas Resource Model

### 4.1 Steady-State Biogas Calculation

**Reference case: 500 t/day MSW input**

| Step | Calculation | Result |
|---|---|---|
| MSW input | 500 t/day | 182,500 t/year |
| OFMSW yield after MBT (65%) | 500 × 0.65 | 325 t/day |
| Moisture adjustment (design TS 12%) | Feed slurry preparation | — |
| VS content (80% of TS) | 325 × 0.12 × 0.80 | 31.2 t VS/day |
| Biogas yield (100 Nm³/t OFMSW wet) | 325 × 100 | 32,500 Nm³/day |
| CH₄ yield (60% of biogas) | 32,500 × 0.60 | 19,500 Nm³ CH₄/day |
| Annual biogas at 95% digester uptime | 32,500 × 365 × 0.95 | 11,278,750 Nm³/year |
| Annual CH₄ | 11,278,750 × 0.60 | 6,767,250 Nm³/year |

### 4.2 Power Generation Calculation

```
Biogas LHV (at 60% CH₄): 21.6 MJ/Nm³
Annual thermal input: 11,278,750 × 21.6 = 243,621,000 MJ/year
Electrical output at 40% efficiency: 243,621,000 × 0.40 = 97,448,400 MJ/year = 27,069 MWh
Plant availability (92%): 27,069 × 0.92 = 24,904 MWh → 2.84 MW average output

Wait — discrepancy with Section 1 of P4-01. Let me recalculate:
At 95% digester uptime, 92% engine availability:
Combined availability: 95% × 92% ≈ 87.4%
Annual biogas at 87.4%: 32,500 × 365 × 0.874 = 10,363,750 Nm³/year
Annual CH₄: 10,363,750 × 0.60 = 6,218,250 Nm³/year
Thermal: 10,363,750 × 21.6 = 223,857,000 MJ = 62,182 MWh(th)
Electrical (40% efficiency): 62,182 × 0.40 = 24,873 MWh/year = 2.84 MW average
Installed capacity (sized for peak): ~3.5–4.0 MW
```

**Financial model basis:**
- Installed capacity: 3.5 MW (3 × J320 Jenbacher @ 1.0 MW + buffer; or 2 × J420 @ 1.5 MW each + 0.5 MW J320)
- Annual net generation: 24,900 MWh (24.9 GWh)
- Design for additional capacity to 4.5–5 MW as yield optimises over operating years

### 4.3 Sensitivity Analysis on Biogas Yield

| Biogas yield assumption | Annual generation (MWh) | Revenue impact (USD) |
|---|---|---|
| 80 Nm³/t OFMSW (P90 conservative) | 19,920 | −USD 498,000/year vs base |
| 100 Nm³/t OFMSW (base) | 24,900 | — |
| 120 Nm³/t OFMSW (upside) | 29,880 | +USD 498,000/year vs base |

**DSCR test at P90 (80 Nm³/t):** Must maintain DSCR ≥ 1.15x at P90 with gate fee and base electricity revenue. Financial model confirms viable (see P4-06).

---

## 5. Digestate Resource Assessment

### 5.1 Digestate Production

| Parameter | Value | Notes |
|---|---|---|
| Input to digester | 325 t OFMSW/day | After MBT |
| Water added (slurry preparation) | ~200 t/day | To achieve 12% TS |
| Total slurry to digester | ~525 t/day | |
| Digester output (digestate slurry) | ~510 t/day | Mass balance (biogas is ~3% of input mass) |
| After dewatering (screw press; 25% TS) | ~100 t/day solid fraction | |
| Liquid fraction | ~410 t/day | |
| After composting maturation | ~55 t/day compost | 45% mass loss in composting |

**Annual compost output:** 55 × 365 = ~20,000 tonnes/year

### 5.2 Digestate Quality Assessment

**Nigerian MSW-AD digestate — expected characteristics:**

| Parameter | Expected range | Standard (EU Compost) | Issue? |
|---|---|---|---|
| pH | 7.5–8.5 | 6.0–8.5 | OK |
| Nitrogen (N) | 1.5–3.0% DM | — | Good fertiliser value |
| Phosphorus (P₂O₅) | 0.5–1.5% DM | — | Good |
| Potassium (K₂O) | 0.8–2.0% DM | — | Good |
| Heavy metals (Cd, Pb, Hg, Cr) | Uncertain — test required | EU limits (Cd: 0.7 mg/kg) | Risk: industrial co-disposal |
| Pathogens (E. coli) | Present in raw digestate | < 1,000 CFU/g (post-pasteurisation) | Mesophilic AD partially inactivates; pasteurisation step adds margin |

**Critical step:** Heavy metal analysis of OFMSW before design. If heavy metals exceed agricultural standards, digestate cannot be sold as compost — must be disposed at landfill (as reject). This eliminates digestate revenue and increases OPEX (disposal cost).

**Mitigation:** Source separate industrial waste from municipal waste stream; reject industrial waste batches with known high metal content at gate.

---

## 6. Independent Engineer (IE) Scope for MSW-AD Resource

The IE for MSW-AD must assess:
1. Waste supply security: WSA terms; waste authority creditworthiness; seasonal availability
2. BMP results: Validate test methodology; confirm yield assumption
3. MBT efficiency: Confirm OFMSW recovery rate in MBT process design
4. Digester performance: Review AD technology selection; HRT and OLR assumptions
5. Digestate quality: Review heavy metal risk; compost market assessment
6. Biogas storage adequacy: 24-hour buffer minimum recommended

**Recommended IEs for Nigerian MSW-AD:**
- Biogas Engineers Ltd (UK) — specialised AD IE
- E4tech / Ricardo Energy & Environment (UK)
- Envirogas International (South Africa — Africa experience)

IE report is required by DFI lenders before credit committee approval.

---

*Document version 1.0 — March 2026*
