# P5-03 — Feedstock and Resource Assessment: Food Waste AD
*Last updated: March 2026 | Part of: 02-projects/P5-FoodWaste-AD*

---

## 1. Feedstock Streams — Characterisation

### 1.1 Brewery Spent Grain

**What it is:** The spent grain (husks, spent malt) remaining after the mashing process in beer production. Extremely high in lignocellulosic fibres and residual proteins.

| Parameter | Value | Notes |
|---|---|---|
| Moisture content | 75–85% (as-produced) | High moisture; easy to pump |
| Total solids (TS) | 15–25% | Dependent on press-off efficiency at brewery |
| Volatile solids (VS) | 85–92% of TS | High VS → good biogas potential |
| BMP (Nm³ CH₄/kg VS) | 0.25–0.35 | Lower than food waste but high volume |
| Biogas yield (Nm³/t wet) | 60–90 Nm³/tonne wet spent grain | |
| CH₄ content | 55–60% | |
| Current value | Animal feed: NGN 0–500/tonne (often collected for free by farmers) | |
| C:N ratio | 30–50:1 | High; benefits from co-digestion with N-rich waste |

**Nigerian brewery production:**
- Nigerian Breweries Ibadan: ~3 million hL beer/year → ~75,000 tonnes/year spent grain = **205 t/day**
- Guinness Nigeria Lagos (Ogba): ~1.8 million hL/year → ~45,000 t/year = **123 t/day**
- International Breweries Sagamu: ~1.5 million hL/year → ~37,500 t/year = **103 t/day**

Each major brewery generates 100–200 tonnes/day spent grain — sufficient to anchor a 2–4 MW AD project.

**Note on animal feed competition:** Spent grain is currently free because the alternative (animal feed market) has been well-developed. The AD project must offer equivalent or better value to the brewery:
1. AD provides wastewater treatment for brewery effluent (compliance value)
2. AD provides electricity at below-grid cost
3. AD eliminates brewery transport logistics for animal feed collection (inconsistent; seasonal)
4. AD provides carbon credit value (Scope 3 reduction for brewery parent company)

### 1.2 Brewery Effluent / Wastewater

Nigerian breweries generate 3–6 litres of wastewater per litre of beer produced:
- Bottle washing water (contaminated with caustic soda)
- Brewing process water (high BOD/COD)
- CIP (clean-in-place) rinse water
- Yeast processing water

| Parameter | Brewery effluent value |
|---|---|
| COD | 2,000–6,000 mg/L |
| BOD | 1,000–3,000 mg/L |
| Flow (typical large brewery) | 2,000–5,000 m³/day |
| Biogas yield from effluent | 0.35 Nm³ CH₄/kg COD removed |
| CH₄ from 3,000 m³/day × 3,000 mg/L COD | 3,000 × 3.0 × 0.35 = 3,150 Nm³ CH₄/day |
| CHP capacity from effluent alone | ~450 kW |

Brewery effluent co-digestion adds meaningful biogas without additional gate fee cost — brewery is already paying for wastewater treatment.

### 1.3 Market Organic Waste

**Mile 12 Market (Lagos) — Africa's largest fresh produce market:**

| Parameter | Value |
|---|---|
| Daily throughput (food/produce) | 1,000–2,000+ tonnes |
| Estimated organic waste (30% spoilage/trim) | 200–400 t/day |
| Composition | 70% vegetable/fruit waste; 20% seafood waste; 10% other |
| Moisture | 85–95% (very wet) |
| VS | 80–90% of TS |
| BMP (Nm³ CH₄/kg VS) | 0.25–0.40 |
| Biogas yield (Nm³/t wet) | 50–80 |
| Gate fee | NGN 2,000–4,000/tonne |

**Market waste limitations:**
- Very high moisture → increases digester volume required per tonne of VS
- Seasonal variation: ±30% by season
- Contamination: Polythene bags mixed in → pre-sorting / bag-ripping required
- Potential heavy metals from fish/seafood waste (trace metals in marine products)

**Recommended for top-up supply:** Include 20–30% market organic waste as supplement to brewery anchor feedstock.

### 1.4 Hotel and Restaurant Waste

| Type | Daily volume (Lagos cluster) | BMP | Gate fee |
|---|---|---|---|
| Restaurant food waste (cooked) | 100–200 t/day | 0.40–0.55 | NGN 5,000–12,000/t |
| Hotel food waste (kitchen + buffet) | 20–50 t/day | 0.40–0.55 | NGN 6,000–12,000/t |
| Supermarket date-expired product | 10–30 t/day | 0.45–0.60 | NGN 5,000–10,000/t |

Hotel and restaurant waste has the highest biogas yield (cooked food; easily biodegradable) and highest gate fee. However:
- Requires food waste segregation at source (separate bin collections)
- Waste collection logistics are complex (multiple small generators)
- Suitable as 10–15% supplement to anchor feedstock

---

## 2. BMP Testing Protocol

### 2.1 Why BMP Testing is Essential

Food waste streams are highly variable. BMP testing of the specific Nigerian brewery spent grain (which may differ from European benchmarks) determines:
- Actual Nm³ CH₄/kg VS for design basis
- Inhibition risk from high protein content (ammonia inhibition) — brewery spent grain has high N content
- Optimal co-digestion ratio (spent grain + effluent + market waste)
- Digestion stability at Nigerian temperature conditions (35–40°C ambient assists or hinders depending on digester temperature management)

### 2.2 BMP Testing Process

| Step | Detail |
|---|---|
| Sample collection | 3 weeks of spent grain sampling from target brewery; separate effluent sampling |
| Sample storage | Refrigerate at 4°C; analyse within 2 weeks of collection |
| Test vessels | 500 mL serum bottles; anaerobic incubation at 37°C |
| Inoculate | Sewage sludge inoculant; I:S ratio = 2:1 (VS basis) |
| Duration | 30 days minimum; until gas production < 1% of cumulative |
| Measure | Daily gas production + CH₄ content (GC-TCD) |
| Calculate | Cumulative Nm³ CH₄/kg VS added; theoretical BMP |
| Also test | Ammonia inhibition: NH₄⁺ concentration after 20 days (brewery grain can cause >3,000 mg/L NH₃ → inhibitory) |

**Ammonia inhibition risk:**
Brewery spent grain is rich in protein → anaerobic digestion releases ammonia. At NH₄⁺ > 3,000 mg/L: severe inhibition; biogas yield drops >50%. Mitigation:
1. Dilute with low-N feedstock (market waste; brewery effluent dilution)
2. Use thermophilic (55°C) operation — better ammonia tolerance
3. Bioaugmentation with specialised microbial inoculant

Test all three co-digestion ratios in BMP: (a) 100% spent grain; (b) 70% grain + 30% effluent; (c) 60% grain + 20% effluent + 20% market waste.

---

## 3. Resource Model

### 3.1 Biogas Generation Calculation

**Reference case: Nigerian Breweries Ibadan brewery; 200 t/day total input**

| Feedstock | Volume (t/day) | VS (t/day) | BMP (Nm³ CH₄/kg VS) | CH₄/day (Nm³) |
|---|---|---|---|---|
| Spent grain | 100 t (50%) | 15.0 | 0.28 | 4,200 |
| Brewery effluent | 60 t (30%) | 1.8 | 0.35 | 630 |
| Market waste (Mile 12) | 40 t (20%) | 4.0 | 0.30 | 1,200 |
| **Total** | **200 t** | **20.8 t VS** | | **6,030 Nm³ CH₄/day** |

```
Daily biogas (at 64% CH₄): 6,030 / 0.64 = 9,422 Nm³/day
Annual biogas (95% digester uptime × 92% engine availability):
  9,422 × 365 × 0.95 × 0.92 = 3,005,000 Nm³/year
Annual CH₄: 3,005,000 × 0.64 = 1,923,200 Nm³ CH₄/year

LHV of biogas: 22.5 MJ/Nm³ (at 64% CH₄)
Thermal energy: 3,005,000 × 22.5 = 67,613 GJ/year
Electrical output at 40% efficiency: 67,613 × 0.40 = 27,045 GJ = 7,513 MWh/year
```

Hmm — this gives only 7,513 MWh/year = ~0.86 MW average. But P5-01 stated 2.5 MW and 19,600 MWh.

Let me reconcile. The discrepancy is because P5-01 used 150 Nm³/tonne wet input as the aggregated yield assumption.

```
At 150 Nm³/tonne wet × 200 t/day: 30,000 Nm³ biogas/day
CH₄ at 64%: 19,200 Nm³/day
Annual CH₄ (87.4% combined uptime): 19,200 × 365 × 0.874 = 6,124,800 Nm³/year
LHV CH₄: 35.8 MJ/Nm³
Thermal: 6,124,800 × 35.8 / 1,000 = 219,268 GJ/year
Electrical at 40%: 87,707 GJ = 24,363 MWh/year ≈ 2.5 MW installed capacity
```

The discrepancy shows the BMP-calculated yield is lower than the aggregated 150 Nm³/tonne assumption from P5-01. This reflects the difference between theoretical and practical yield:
- Spent grain alone (0.28 Nm³/kg VS × 75 kg VS/tonne = 21 Nm³/t, not 150)
- The 150 Nm³/tonne figure assumes high-quality fresh food waste, not primarily spent grain

**Correction for brewery-dominant model:** Spent grain is not a high-yield feedstock on a per-tonne-wet basis (high moisture, moderate VS yield). The 150 Nm³/tonne is more appropriate for restaurant waste or fresh food waste.

**Revised reference project:** To achieve 2.5 MW, the brewery anchor model requires:
- Larger total input: 400–500 t/day combined (spent grain + effluent + market waste)
- Or a brewery with very high effluent loading that adds substantial biogas

**Revised viable project scale with brewery anchor:**
- 200 t/day input (spent grain-heavy): ~800 kW CHP
- 400 t/day input: ~1.5–2 MW CHP
- 500 t/day + brewery effluent + market waste: 2–3 MW CHP

**Financial model adjusts:** Use 300 t/day total input (70% brewery; 30% market/commercial); ~1.5 MW CHP for conservative case; 400 t/day / 2.0 MW for upside.

### 3.2 Seasonal and Operational Variation

| Season | Spent grain volume | Market waste volume | Total input | Notes |
|---|---|---|---|---|
| Dry season (harmattan) | Stable | −15% | −8% | Market organic volumes lower |
| Rainy season | Stable | +15% | +8% | More fresh produce spoilage |
| Brewery maintenance shutdown | −100% for 2–4 weeks | Stable | −35–70% | Gas storage buffer critical |

**Digester + gas storage design for brewery shutdown:**
- Gas holder: 24-hour buffer at full production
- Digester: Continue feeding market waste during brewery shutdown (digester remains active; biogas yield drops)
- Engine: Reduce to 2-engine operation during brewery shutdown

---

## 4. Waste Supply Contract Requirements

### 4.1 Brewery Supply Agreement

| Term | Requirement |
|---|---|
| Annual volume | Minimum 80% of design annual volume |
| Delivery schedule | Daily delivery by brewery tanker/conveyor; 24/7 |
| Quality specification | Spent grain: TS ≥ 12%; VS ≥ 85% of TS; no caustic contamination |
| Price | NGN 0 (free collection from brewery) — developer collects at brewery expense |
| Effluent volume | Minimum 1,500 m³/day brewery effluent to AD; COD ≥ 1,500 mg/L |
| Shutdown notice | 30-day notice for planned maintenance shutdowns |
| Term | 20 years |

**Brewery incentives:**
- Developer pays for spent grain collection (eliminating brewery logistics cost)
- Developer treats brewery effluent to required standards
- Developer supplies discounted electricity and heat to brewery
- Developer provides carbon credit support for brewery Scope 3 reporting

### 4.2 Market Waste Supply Agreement

- Agreement with LASG Market Authority (for Mile 12, Oshodi) or Kano State
- Minimum 60% of contracted volume weekly (seasonal variation accepted)
- Gate fee: NGN 3,000/tonne (modest; creates market authority incentive)
- Quality: < 5% contamination (non-organic); sorter at AD gate

---

*Document version 1.0 — March 2026*
