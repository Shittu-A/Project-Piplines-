# P4-01 — Project Overview: Municipal Solid Waste Anaerobic Digestion (MSW-AD)
*Last updated: March 2026 | Part of: 02-projects/P4-MSW-AD*

---

## 1. Executive Summary

**Project type:** Mechanical-biological treatment (MBT) of municipal solid waste, with anaerobic digestion (AD) of the organic fraction, producing biogas for electricity generation and digestate for use as a soil amendment.

**The opportunity:** Lagos, Abuja, and other Nigerian cities generate 15,000–30,000 tonnes/day of mixed municipal solid waste, of which 60–70% is biodegradable organic material. This organic fraction is currently either landfilled (contributing to uncontrolled LFG emissions) or disposed of as open waste. A well-sited MSW-AD facility receiving 500–1,000 tonnes/day of MSW can generate 3–6 MW of clean electricity while diverting waste from landfill and recovering nutrient-rich digestate.

**Why MSW-AD for Nigeria:**
- Nigerian MSW is exceptionally organic-rich (60–70% vs. 30–40% in European MSW)
- Organic-rich waste has high biogas yield per tonne
- Urban waste management authorities are under pressure to reduce landfill loads
- Gate fee revenue provides a second income stream independent of energy and carbon
- Digestate market exists in proximity to Lagos and Abuja (agricultural regions within 50 km)

**Bankability rating:** Conditionally bankable (with contracted offtake, gate fee agreements, and feedstock supply agreements from creditworthy waste authorities). Higher complexity than P1 LFGE — requires MBT front-end and feedstock sorting. Requires one creditworthy anchor waste generator to guarantee minimum tonnage.

---

## 2. Nigerian MSW-AD Opportunity

### 2.1 Market Context

Nigerian urban solid waste management is in a state of chronic under-investment:
- Lagos generates ~13,500 tonnes/day of MSW; <60% is formally collected
- Abuja generates ~4,000 tonnes/day; better formal collection (~75%) due to FCT oversight
- Informal sector (scavengers, waste pickers) pre-sort plastics, metals, paper; organic fraction dominates what reaches formal disposal

For MSW-AD:
- 60–70% organic content means biogas yield is very favourable
- Feedstock is abundant and essentially free (gate fee is a payment to accept waste, not for feedstock)
- Moisture content is high (50–65%) — reduces drying costs; AD prefers high-moisture organic feedstock

### 2.2 Priority Locations

| Location | Rationale | Scale potential | Priority |
|---|---|---|---|
| Agbara Industrial Estate, Ogun State | Near Lagos; Nestlé, P&G, Unilever as offtakers + waste generators; industrial park management | 500–800 t/day input; 4–6 MW | Highest |
| Lekki Free Trade Zone, Lagos | High organic waste from LFTZ food, light industry; Dangote-adjacent; LFTZ infrastructure advantage | 300–600 t/day; 2–4 MW | High |
| Kano Agricultural/Food Processing Zone | Organic waste from food processors; northern Nigeria power gap; grid unreliable | 300–500 t/day; 2–3 MW | Medium |
| Abuja (Gosa vicinity) | FCT authority waste; AEPB counterparty; federal institution offtakers | 400–700 t/day; 3–5 MW | High |

---

## 3. Technology Description

### 3.1 Process Overview

MSW-AD requires a mechanical pre-treatment step before digestion — unlike source-separated organic waste (P5), mixed MSW contains plastics, glass, metals, and other non-digestible materials that must be removed.

**Full process flow:**

```
[MSW collection vehicles]
        ↓ reception hall (tipping floor; odour-controlled building)
[Bag splitting / waste shredding — 200–400mm piece size]
        ↓
[Mechanical sorting (trommel screen + magnetic separator)]
        ↓ → Recyclables extracted (metals, dense plastics — sold)
        ↓ → Reject fraction (inerts, non-organic) → landfill residue (30–40% by weight)
[Organic fraction (OFMSW) — 60–70% of input]
        ↓ slurry preparation (water addition; 12–15% dry solids)
[Anaerobic digester (CSTR; 37°C mesophilic; 20–25 day HRT)]
        ↓ → Biogas output (55–65% CH₄)
        ↓ → Digestate slurry
[Biogas storage (gas holder; 4–6 hours buffer)]
        ↓ H₂S removal (iron sponge) + moisture removal
[Gas engine-generator sets (CHP mode)]
        ↓
[Electrical output to captive industrial PPA]
[Heat recovery (optional; pasteurisation, drying)]
[Digestate dewatering (screw press or centrifuge)]
        ↓
[Liquid fraction → land application / effluent treatment]
[Solid fraction → compost maturation → agricultural amendment]
```

### 3.2 Anaerobic Digestion System

**Configuration:** Continuous Stirred Tank Reactor (CSTR) — the dominant technology for wet AD of mixed organic waste.

**Key parameters:**

| Parameter | Value | Notes |
|---|---|---|
| Feedstock | Organic fraction of MSW (OFMSW) | After MBT pre-sorting |
| Total solids (TS) content | 10–14% | Wet AD range |
| Volatile solids (VS) content | 70–80% of TS | High in Nigerian MSW |
| Hydraulic retention time (HRT) | 20–28 days | Mesophilic; typical MSW-AD |
| Operating temperature | 35–38°C (mesophilic) | Thermophilic (50–55°C) is alternative; higher gas yield but more sensitive |
| Biogas yield | 100–150 Nm³/tonne OFMSW | Nigerian MSW (high organic content) |
| CH₄ content of biogas | 55–65% | OFMSW-fed digesters |
| Organic loading rate (OLR) | 2–4 kg VS/m³/day | Typical CSTR range |
| Digester volume (500 t/day input) | 8,000–12,000 m³ | 2–3 digesters in series |

### 3.3 Mechanical Pre-Treatment

**MBT front-end components:**

| Equipment | Purpose | Capacity |
|---|---|---|
| Reception hall + tipping floor | Receive MSW; bag breaking; initial sorting | Full site throughput |
| Primary shredder | Reduce particle size to 300–500mm | 30–50 t/hr |
| Trommel screen (80–120mm screen) | Separate organic fraction (< screen size) from larger impurities | 30–50 t/hr |
| Magnetic separator | Remove ferrous metals → recycling | Inline |
| Ballistic separator (optional) | Separate 2D (flat) from 3D (bottle-shaped) materials | Optional |
| Secondary shredder | Reduce organic fraction to 50–80mm for AD pump feeding | 25–40 t/hr |
| Slurry tank + pump | Water addition; homogenise feed slurry for pumped digester feeding | 500–1,000 m³ |

### 3.4 Digestate Management

**Digestate from MSW-AD has a complex composition:**
- High nutrient value (N, P, K) — useful as agricultural amendment
- Potential contamination from heavy metals (Lagos MSW includes some industrial waste co-disposal)
- Odour if not properly stabilised

**Digestate processing chain:**
1. Dewatering (screw press → 25–30% dry solids solid fraction; liquid fraction)
2. Composting / aerobic stabilisation (solid fraction; 3–6 weeks windrow maturation)
3. Compost quality testing (heavy metals, pathogens — per NASC standards)
4. Compost sale to: farmers, landscape contractors, urban agriculture (Lagos periurban)
5. Liquid fraction: land application (if nutrient-safe) or wastewater treatment + discharge

---

## 4. Revenue Stack

### 4.1 Gate Fee Revenue (Primary — Non-Energy)

Gate fee is the payment received from waste generators or municipal waste authorities for accepting waste at the AD facility.

**Gate fee structure:**
- MSW from LAWMA / OSWMA: NGN 4,000–7,000/tonne (USD 2.5–4.4/tonne)
- Commercial organic waste (market, restaurant, food processing): NGN 8,000–15,000/tonne
- Industrial organic waste (brewery, food manufacturer): NGN 12,000–20,000/tonne

**Annual gate fee revenue (500 t/day input; base case NGN 6,000/tonne):**
```
500 t/day × 365 × NGN 6,000 = NGN 1,095,000,000/year = USD 684,375/year
```

Gate fee is an NGN revenue stream. This creates FX exposure — see Section 6.

### 4.2 Electricity Revenue (PPA)

**Biogas to power calculation (500 t/day input):**
```
OFMSW yield (65% of MSW input): 325 t/day
Biogas yield: 120 Nm³/tonne OFMSW
Daily biogas: 325 × 120 = 39,000 Nm³/day
Annual biogas: 39,000 × 365 × 92% availability = 13,103,400 Nm³/year
CH₄ in biogas: 13,103,400 × 60% = 7,862,040 Nm³/year
Thermal input: 7,862,040 × 35.8 MJ/Nm³ = 281,461,032 MJ/year = 78,184 MWh(th)
Electrical output at 40% efficiency: 78,184 × 0.40 = 31,274 MWh/year
Installed capacity: 31,274,000 kWh / 8,059 hr = 3,880 kW ≈ 4 MW
```

A 500 t/day MSW-AD facility supports approximately 3.5–4 MW installed capacity.

**PPA revenue (at USD 0.10/kWh):**
```
31,274,000 kWh × USD 0.10 = USD 3,127,400/year
```

### 4.3 Carbon Credits

**Applicable methodologies:**
- VCS AMS-III.D: Methane recovery in animal/MSW solid waste management — credit for biogas capture and utilisation
- VCS ACM0022: Alternative to landfill disposal — credit for MSW diverted from landfill (avoided landfill methane)
- Gold Standard: MSW-AD methodology (community SDG benefits strong; GS premium)

**Credit calculation:**
- Avoided landfill methane: Each tonne of OFMSW diverted generates ~0.22 tCO₂e avoided landfill credit
- Biogas utilisation: Additional credit for CH₄ captured and used (vs. vented)
- Grid displacement: Additional credit for clean electricity replacing grid power

**Annual credits (500 t/day, base case):**
```
OFMSW diverted: 325 t/day × 365 = 118,625 t/year
Avoided landfill credit: 118,625 × 0.22 = 26,098 tCO₂e
Biogas utilisation credit: ~8,000 tCO₂e
Grid displacement credit: ~13,000 tCO₂e
Buffer pool deduction (5%): −2,355 tCO₂e
Net credits: ~44,743 tCO₂e/year
```

**Annual carbon revenue:**
```
25,000 tCO₂e contracted × USD 10/tCO₂e = USD 250,000/year (forward, 56% of total)
18,000 tCO₂e spot × USD 14/tCO₂e = USD 252,000/year
Total: USD 502,000/year
DFI bankable (50% haircut on contracted): USD 125,000/year
```

### 4.4 Digestate Revenue

**Market assessment:**
- Compost from OFMSW-AD can be sold at NGN 3,000–8,000/tonne dry weight
- 500 t/day input → ~50 t/day compost output (after dewatering + stabilisation + moisture loss)
- Annual compost: 18,250 tonnes at NGN 5,000/tonne = NGN 91,250,000 = USD 57,031/year

Note: Compost revenue is contingent on quality (heavy metals test). If Lagos MSW quality is poor, compost may need to go to land application at zero revenue. Model with USD 0 compost revenue in conservative case.

### 4.5 Revenue Summary (500 t/day, Reference Case)

| Revenue Stream | Annual (USD) | Notes |
|---|---|---|
| PPA electricity sales | USD 3,127,400 | USD 0.10/kWh |
| Gate fees | USD 684,375 | NGN 6,000/tonne; at NGN 1,600/USD |
| Carbon credits (contracted 56%) | USD 250,000 | 25,000 tCO₂e × USD 10 |
| Carbon credits (spot 44%) | USD 252,000 | 18,000 tCO₂e × USD 14 |
| Digestate/compost | USD 57,031 | Conservative |
| **Total Revenue** | **USD 4,370,806** | |
| DFI DSCR revenue | USD 3,938,775 | Excludes spot carbon; 50% haircut on contracted |

---

## 5. Financial Snapshot (500 t/day, 4 MW Reference)

| Metric | Value |
|---|---|
| Total CAPEX | USD 18–22M |
| Debt (70% of CAPEX) | USD 12.6–15.4M |
| Equity (30%) | USD 5.4–6.6M |
| Annual Revenue (Year 3) | USD 4.4M |
| Annual OPEX | USD 1.1M |
| EBITDA | USD 3.3M |
| Annual Debt Service | ~USD 1.8–2.1M |
| DSCR (base case) | ~1.40–1.55x |
| Project IRR | 12–16% |
| Equity IRR | 17–23% |
| Simple payback (equity) | 5–7 years |

---

## 6. Development Pathway

| Phase | Key Milestones | Timeline |
|---|---|---|
| Origination | Site selection; LAWMA/OSWMA waste supply agreement; offtaker mapping | Month 1–6 |
| Pre-feasibility | BMP testing (OFMSW); MBT equipment selection; gate fee survey | Month 3–9 |
| Feasibility | ESIA baseline; biogas resource model; full financial model | Month 6–18 |
| Bankability | Waste supply agreement executed; PPA executed; EPC tender | Month 12–24 |
| Financial close | All CPs met; DFI committed; Pioneer Status filed | Month 24–36 |
| Construction | MBT + AD plant construction; utilities | Month 30–48 |
| COD | Commercial operations; first power delivery; VCS registration | Month 42–54 |

---

## 7. Key Risks and Mitigants

| Risk | Severity | Mitigation |
|---|---|---|
| Waste composition variability | High | BMP testing pre-design; conservative biogas yield assumption; robust MBT front-end |
| Gate fee collection (NGN revenue) | Medium | USD-indexed gate fee (or partial USD billing for industrial waste) |
| Digestate quality fails (heavy metals) | Medium | Separate industrial waste stream; test OFMSW pre-design; composting buffer period |
| Odour complaints (community) | High | Fully enclosed reception hall; negative pressure; biofilter on exhaust air |
| Feedstock supply shortfall | High | Waste supply agreement (WSA) with minimum tonnage guarantee; multiple waste suppliers |
| MBT reject disposal | Medium | Landfill tipping agreement for rejects (30–40% of input by weight) |

---

*Document version 1.0 — March 2026*
