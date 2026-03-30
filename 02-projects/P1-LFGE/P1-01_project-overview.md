# P1-01 — Project Overview: Landfill Gas to Electricity (LFGE)
*Last updated: March 2026 | Part of: 02-projects/P1-LFGE*

---

## 1. Executive Summary

**Project type:** Capture of landfill gas (LFG) from active or recently active municipal solid waste landfills and conversion to electricity via reciprocating gas engine-generators.

**The opportunity:** Nigeria has no operating LFG-to-electricity project. Olusosun landfill in Lagos alone generates an estimated 8,000–14,000 Nm³/hour of landfill gas, currently entirely vented to atmosphere. At 5 MW installed capacity, a single LFG project at Olusosun would generate approximately 40 GWh/year of clean electricity while destroying methane equivalent to 25,000–40,000 tCO₂e/year.

**Why now:** Lagos industrial electricity demand is severely under-served. The industrial captive PPA market has matured — Nigerian Breweries, Dangote, Coca-Cola Nigeria, and others are actively seeking reliable, cost-competitive renewable power. Simultaneously, LAWMA is under increasing political pressure to modernise landfill operations.

**Bankability rating:** Investment Ready (with contracted offtake and feedstock agreement). The combination of proven technology, strong industrial offtake demand, and VCS carbon credits creates a robust three-stream revenue model.

---

## 2. The Nigerian Opportunity

LFGE is the most commercially mature of the 7 project types. The technology is proven globally with thousands of operating references. The Nigerian market gap is not technical — it is commercial and institutional. No developer has yet closed the combination of:
- LAWMA/state authority gas rights agreement
- Industrial captive PPA with a creditworthy offtaker
- VCS carbon credit registration
- DFI project finance commitment

This pipeline targets that gap.

**Priority sites:**
1. Olusosun Landfill, Lagos — 8–15 MW potential; highest priority
2. Gosa/Mpape, Abuja — 2–5 MW; FCT regulatory advantage
3. Ajakanga, Ibadan — 1.5–3 MW; Nigerian Breweries proximity
4. Kano Wudil — 1.5–3 MW; northern Nigeria power gap

---

## 3. Technology Description

### 3.1 Process Flow

```
[Landfill waste body]
        ↓ anaerobic decomposition
[LFG generation in waste body — CH₄ 45–60%]
        ↓ vertical extraction wells + horizontal headers
[Gas collection manifold — blower-assisted]
        ↓ condensate knockout + moisture removal
[H₂S removal — iron sponge or activated carbon bed]
        ↓ siloxane removal (activated carbon)
[Gas treatment skid — clean gas to engine]
        ↓ gas engine-generator sets (reciprocating)
[Electrical output — 11kV or 33kV]
        ↓ transformer + metering
[Delivery to captive offtaker (direct wire) or DISCO grid]
```

### 3.2 Gas Engine Technology

**Recommended equipment:** INNIO Jenbacher J320, J420, or J620 series (via Clarke Energy Nigeria)
- J320: 1.0 MW per unit; suitable for smaller sites (1–3 MW total)
- J420: 1.5 MW per unit; most common for 3–8 MW projects
- J620: 4.4 MW per unit; for larger projects (>8 MW)
- Electrical efficiency: 38–42% (net, LFG-grade gas)
- Alternative: Caterpillar G3520 (2 MW per unit; Mantrac Nigeria distribution)

**Engine configuration:** Multiple engines in parallel. Minimum 2 engines for reliability (N-1 redundancy); 3+ engines for projects > 3 MW.

**Gas quality requirements:**
- CH₄: > 35% (acceptable for modified engines; standard configuration requires > 45%)
- H₂S: < 100 ppm (after treatment)
- Siloxanes: < 5 mg/Nm³ (after treatment)
- Moisture: Dewpoint < −5°C (after knockout and drying)

### 3.3 LFG Collection System

**Vertical extraction wells:**
- Drilled to 70–80% of waste depth
- 150–200mm diameter; perforated HDPE casing
- Spacing: 30–60m centres (closer spacing = higher collection efficiency)
- Each well connected to horizontal header (100–160mm HDPE)
- Wells equipped with individual flow control valves for optimisation

**Blower station:**
- Creates negative pressure across the well field (-5 to -25 cm H₂O)
- Positive pressure to engine inlet
- Blower capacity sized to 110% of design LFG flow rate
- Duplex blower configuration (N+1 redundancy)

**Collection efficiency targets:**
- Year 1–2 (partial well field): 40–50%
- Year 3–5 (full well field, optimised): 55–65%
- Year 5+ (mature operation, routine well maintenance): 60–70%

Note: Nigerian landfill collection efficiency is lower than European benchmarks due to: daily cover practice, site access for well maintenance, gas migration through waste body heterogeneity. Model conservatively.

---

## 4. The Nigerian LFGE Revenue Stack

### 4.1 Primary Revenue — Industrial Captive PPA

Target offtaker sectors:
- **Breweries** (Nigerian Breweries, Guinness Nigeria, International Breweries): 3–10 MW per plant; captive power need; multinational parent guarantee
- **Cement companies** (Dangote Cement Ibese, Lafarge Ewekoro): Large power demand; premium payers for reliability
- **Telecoms tower clusters** (IHS Towers, ATC Nigeria): 1–5 MW aggregated demand per cluster; USD-indexed billing
- **Data centres** (Rack Centre Lagos, MainOne/Equinix): 24/7 firm power requirement; ESG-driven procurement

**PPA pricing:** USD 0.09–0.11/kWh; USD-indexed; 10–15 year term

**Annual electricity revenue (5 MW project):**
```
Net generation: 5,000 kW × 8,322 hours × 92% availability = 38,421,600 kWh/year
Revenue: 38,421,600 × USD 0.10 = USD 3,842,160/year
```

### 4.2 Secondary Revenue — Carbon Credits

**Standard:** Verra VCS, ACM0001 (or AMS-III.G if < 60,000 tCO₂e/year)

**Annual credits (5 MW project, medium-quality site):**
```
LFG collected: 2,800 Nm³/hour × 8,760 hours = 24,528,000 Nm³/year
CH₄ in LFG: 24,528,000 × 52% = 12,754,560 Nm³/year
CH₄ mass: 12,754,560 × 0.000717 tonnes/Nm³ = 9,145 tonnes CH₄/year
CO₂e: 9,145 × 30 (GWP100) = 274,350 tCO₂e/year methane destruction
Less project emissions (engine CO₂): ~25,000 tCO₂e
Net credits: ~25,000 tCO₂e/year (approximate; precise calculation per ACM0001)
```

**Annual carbon revenue:**
```
25,000 tCO₂e × USD 12/tCO₂e = USD 300,000/year (gross)
DFI DSCR credit (50%): USD 150,000/year
```

### 4.3 Revenue Summary (5 MW Reference Project)

| Revenue Stream | Annual (USD) | Notes |
|---|---|---|
| PPA electricity sales | USD 3,842,160 | USD 0.10/kWh; 92% availability |
| Carbon credits (forward, 40%) | USD 120,000 | 10,000 tCO₂e × USD 12 |
| Carbon credits (spot, 60%) | USD 180,000 | 15,000 tCO₂e × USD 12 |
| **Total Revenue** | **USD 4,142,160** | |
| Carbon for DSCR (50% haircut on contracted) | USD 60,000 | IFC treatment |
| **DSCR Revenue** | **USD 3,902,160** | |

---

## 5. Financial Snapshot (5 MW Reference, Medium Site)

| Metric | Value |
|---|---|
| Total CAPEX | USD 10.0–12.5M |
| Debt (72% of CAPEX) | USD 7.2–9.0M |
| Equity (28%) | USD 2.8–3.5M |
| Annual Revenue (Year 3, full operation) | USD 4.1M |
| Annual OPEX | USD 0.5M |
| EBITDA | USD 3.6M |
| Annual Debt Service | ~USD 1.0–1.2M |
| DSCR (base case) | ~1.45–1.60x |
| Project IRR (unlevered) | 13–17% |
| Equity IRR (levered) | 18–26% |
| Simple payback (equity) | 4–6 years |

---

## 6. Development Pathway

| Phase | Key Milestones | Timeline |
|---|---|---|
| Origination | LAWMA/site authority engagement; term sheet for gas rights | Month 1–6 |
| Pre-feasibility | LandGEM resource model; industrial offtaker mapping; PPA term sheet | Month 3–9 |
| Feasibility | ESIA baseline; LFG well test programme; PDD development begins | Month 6–18 |
| Bankability | Gas rights agreement signed; PPA executed; NERC licence applied; VCS registration | Month 12–24 |
| Financial close | All CPs met; DFI loan commitment; equity committed | Month 24–36 |
| Construction | EPC construction; well field development | Month 30–48 |
| COD | Commercial operations; first power delivery; MRV system live | Month 42–54 |

---

## 7. Key Risks and Mitigants

| Risk | Severity | Mitigation |
|---|---|---|
| LFG resource below model | High | Conservative LandGEM inputs; well test programme pre-financial close; gas volume guarantee in GRSA |
| LAWMA institutional capacity / political risk | High | Engage at Commissioner and MD level; ratify at State Executive; include assignment to successors |
| Waste picker social conflict | Medium-High | Early PS5 assessment; formal waste picker census; engagement plan; exclusion zone design |
| H₂S higher than expected | Medium | Gas sampling campaign before EPC; specify gas treatment conservatively; EPC performance guarantee |
| Grid connection delay (wheeled arrangement) | Medium | Pursue direct-wire captive PPA to eliminate grid dependency; grid connection as backup |
| DFI credit risk on DISCO | High | Industrial captive PPA eliminates this risk entirely |
| Pioneer Status not granted | Low-Medium | Confirm eligibility early; file application pre-financial close; model without pioneer period as downside |

---

## 8. Comparable Projects

- Accra LFGE, Ghana (2 MW; operational 2012; CDM registered) — best comparable
- Bisasar Road LFGE, South Africa (10 MW; operational; grid-connected) — scale reference
- Multiple US and European LFGE projects (via Clarke Energy / Jenbacher reference list)

---

*Document version 1.0 — March 2026*
