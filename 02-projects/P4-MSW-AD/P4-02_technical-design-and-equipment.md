# P4-02 — Technical Design and Equipment: MSW-AD
*Last updated: March 2026 | Part of: 02-projects/P4-MSW-AD*

---

## 1. Design Basis

**Reference project:** 500 t/day MSW input capacity; 3.5–4.0 MW installed electrical capacity
**Location reference:** Agbara Industrial Estate, Ogun State (Lagos peri-urban)
**Design life:** 20 years
**Plant availability target:** 92% (engine); 95% (digestion system)

---

## 2. Mechanical Pre-Treatment (MBT) System

### 2.1 Reception and Waste Handling

**Reception hall:**
- Fully enclosed building; negative-pressure maintained
- Steel frame structure; insulated cladding; concrete apron
- Design: 5,000 m² footprint for 500 t/day throughput (minimum 6-hour vehicle queuing capacity)
- Tipping floor area: 2,500 m² at 3m clearance height
- Biofilter on exhaust air (odour control): polypropylene media; water irrigation; continuous fan
- Fire detection and suppression system (refuse fires in reception are common)

**Waste reception control:**
- Weighbridge (50-tonne capacity): all incoming vehicles weighed in/out
- Visual inspection at gate: reject obviously contaminated loads
- Sampling regime: Weekly sampling for composition monitoring

### 2.2 Pre-Shredder

| Parameter | Specification |
|---|---|
| Type | Slow-speed, high-torque shredder (2-shaft) |
| Capacity | 35–50 t/hr |
| Output size | 200–400mm |
| Drive power | 110–160 kW |
| Suitable material | Bagged MSW; bulky waste |
| Brand reference | Lindner Komet or Doppstadt DW 3060 |

**Function:** Opens bags; reduces particle size for trommel screening.

### 2.3 Trommel Screen

| Parameter | Specification |
|---|---|
| Drum diameter | 3.0–3.5m |
| Drum length | 8–12m |
| Screen size | 80mm primary; 120mm secondary |
| Throughput | 30–45 t/hr |
| Drive power | 22–37 kW |
| Output: Unders (< 80mm) | OFMSW fraction — to AD; typically 60–70% by weight |
| Output: Overs (> 80mm) | Recyclables + rejects — to further sorting or landfill |

**Trommel note:** At 80mm screen, Nigerian MSW: ~65% passes as OFMSW (food, fine organic, soil). European plants achieve similar at 60–70mm screen size due to different particle size distribution.

### 2.4 Magnetic Separator

| Parameter | Specification |
|---|---|
| Type | Overband electromagnetic separator on conveyor |
| Throughput | Full trommel throughput |
| Recovery | > 95% of ferrous metals in stream |
| Output | Baled or loose ferrous scrap (sold to scrap dealers; NGN 100–300/kg) |

### 2.5 Ballistic Separator (Optional)

For sites with high plastic film content (common in Lagos), a ballistic separator on the overs fraction:
- Separates 3D objects (bottles, cans) from 2D flat materials (plastic films, paper)
- Allows 3D stream to go to secondary MRF (material recovery) → recyclables revenue
- 2D stream (plastic films) → refuse-derived fuel (RDF) or landfill reject
- Cost: USD 400,000–700,000 for full-sized unit
- Decision: Include if recyclables market in Lagos warrants (Lagos scrap plastic market is active)

### 2.6 Secondary Shredder (Bioprep / Pulper)

| Parameter | Specification |
|---|---|
| Type | Wet pulper or secondary shredder |
| Function | Reduce OFMSW to < 50mm; homogenise; begin slurrification |
| Capacity | 25–35 t/hr |
| Water addition | ~50% by weight of OFMSW |
| Output | Slurry at 12–16% TS; suitable for pump feeding |

**Alternative:** Hydraulic pulper (high-intensity mixing tank with water injection; very good homogenisation; higher capital cost but lower maintenance than shredder).

---

## 3. Anaerobic Digestion System

### 3.1 Digester Configuration

**Technology selection: CSTR (Continuous Stirred Tank Reactor) — Wet digestion (10–14% TS)**

Justification for wet digestion over dry digestion for Nigerian MSW:
- Nigerian OFMSW is naturally high-moisture — wet process suits feedstock characteristics
- Wet process is more established globally with wider technology base
- Dry digestion (DRANCO, Kompogas) suits low-moisture feedstocks (lignocellulosic)
- Lower mixing energy per unit biogas in wet process for organic-rich feedstock

**Number of digesters:** 3 × CSTR digesters in parallel
- Each digester: ~2,800 m³ working volume
- Total working volume: 8,400 m³
- Redundancy: With 2 digesters running at full load: 67% capacity → revenue protection during maintenance

### 3.2 Digester Specification

| Parameter | Specification |
|---|---|
| Construction | Reinforced concrete (preferred) or welded steel (Weltec alternative) |
| Geometry | Cylindrical; vertical; flat roof |
| Diameter | 20m per tank |
| Wall height | 9m |
| Working volume | ~2,800 m³ per digester |
| Design TS | 12% |
| HRT | 24 days at design flow |
| Temperature | 37°C (mesophilic) ± 1°C |
| Heating | Hot water jacket heating + internal heating coils (hot water from engine CHP) |
| Mixing | Mechanical mixer (slow-speed propeller) + recirculation pump |
| Gas dome | Flexible gas dome (gas holder integrated in digester roof) |
| Instrumentation | pH, temperature, gas flow, gas composition (on each digester) |

**Feed system:**
- Feed pump: Progressive cavity pump (handles slurry with high solids); duty/standby
- Feeding schedule: Continuous (24/7 at constant feed rate)
- Feed rate: 525 t/day slurry total (325 t OFMSW + 200 t process water)

**Digestate extraction:**
- Overflow weir extraction (continuous)
- Level-controlled to maintain HRT
- Digestate pumped to intermediate storage tank (500 m³; pre-dewatering buffer)

### 3.3 Gas Storage

| Parameter | Specification |
|---|---|
| Type | Low-pressure gas holder (double-membrane; stainless steel base ring) |
| Volume | 1,000 m³ (approximately 2.4 hours buffer at design gas production) |
| Operating pressure | 5–20 mbar |
| Gas holder sizing note | 24-hour buffer preferable if space permits (reduces engine cycling) |
| Pressure regulation | Automatic pressure relief valve; low-pressure alarm → engine load-shedding |

### 3.4 Biogas Treatment

**H₂S removal (critical for engine protection):**

MSW-AD biogas typically contains 500–3,000 ppm H₂S (higher than LFG; due to protein-rich food waste). Jenbacher engines require < 200 ppm (ideally < 100 ppm).

| Technology | H₂S range | Cost | Nigeria suitability |
|---|---|---|---|
| Iron sponge | 100–500 ppm (inlet) | Low | Suitable; but media changeout required |
| Biological desulphurisation (in-digester air injection) | 200–2,000 ppm | Low operating cost | Preferred first step; reduces H₂S 70–90% in digester |
| Activated carbon (polishing) | < 200 ppm (after bio-desulphurisation) | Medium | Polish after bio step |

**Recommended combination:**
1. **Biological desulphurisation** (micro-dosing air at 0.5–1% of gas volume into gas dome): Reduces H₂S from 2,000 ppm to 200–400 ppm
2. **Iron sponge polishing** (lead-lag vessels): Reduces from 400 ppm to < 50 ppm
3. **Activated carbon guard bed**: Final polishing to < 20 ppm before Jenbacher inlet

**Gas drying:**
- Refrigeration chiller: dewpoint to −5°C
- Water condensate from drying: discharge to process water or effluent treatment

**Siloxane removal:** MSW-AD biogas contains lower siloxanes than LFG (no consumer electronics decomposition in fresh waste). However, monitor and add activated carbon if siloxane > 5 mg/Nm³ Si.

---

## 4. Power Generation Equipment

### 4.1 Engine Selection

**Recommended: INNIO Jenbacher J320 (1.0 MW) or J420 (1.4 MW) series**

Configuration for 3.5 MW nominal:
- **Option A:** 3 × J420 GS-A (biogas version); 3 × 1,499 kW = 4,497 kW → derated to ~4,200 kW at Lagos ambient
- **Option B:** 4 × J320 GS-A (biogas version); 4 × 1,063 kW = 4,252 kW → 3,980 kW derated

Option A (3 × J420) preferred for capital cost and O&M efficiency. Option B provides better N-1 redundancy and lower single-unit replacement cost.

**Gas quality requirements (Jenbacher biogas spec):**
- CH₄: ≥ 45% (MSW-AD typically 55–62% — comfortable margin)
- H₂S: < 200 ppm (after treatment, targeting < 100 ppm)
- Siloxanes: < 5 mg/Nm³ Si
- Moisture: dewpoint < −5°C

All requirements achievable with the treatment train described above.

**CHP integration:**
- Engine jacket water cooling: 250–350 kW heat per J420 engine
- Available heat per J420: ~500 kW at engine outlet
- CHP use options: (a) Digester heating (heat demand ~150 kW per digester at steady state); (b) Compost drying; (c) Sale to adjacent industrial process heat user

At Agbara Industrial Estate: Nestlé, Unilever, and P&G have industrial process heat needs. CHP heat sale at USD 3–5/GJ could add USD 100,000–200,000/year revenue. Model as upside only until buyer confirmed.

---

## 5. Digestate Processing

### 5.1 Dewatering System

| Parameter | Specification |
|---|---|
| Technology | Twin-roll screw press (preferred) or decanter centrifuge |
| Throughput capacity | 25–35 t/hr digestate slurry |
| Output solid content | 25–30% TS |
| Polymer addition | PAM flocculant: 2–4 kg/tonne dry solids |
| Annual polymer cost | ~USD 45,000/year |
| Solid output | ~100 t/day (dewatered digestate for composting) |
| Liquid output (filtrate) | ~400 t/day (return to process or effluent treatment) |

### 5.2 Compost Maturation

| Parameter | Specification |
|---|---|
| Technology | Windrow composting (covered; aerated) |
| Site area | 5,000 m² (covered; roof structure; drainage apron) |
| Retention time | 6–8 weeks maturation after dewatering |
| Turning | 2× per week (tractor-mounted compost turner) |
| Aeration | Passive + forced air via perforated floor pipes |
| Odour control | Enclosed building with biofilter on exhaust |
| Output | ~55 t/day mature compost (after moisture loss in composting) |
| Quality testing | Heavy metals + pathogens quarterly (laboratory) |

### 5.3 Liquid Effluent Treatment

Digester liquid fraction (400 t/day) requires treatment before discharge:
- Nutrient-rich (high N, P): cannot be discharged to watercourse without treatment
- Treatment options: constructed wetland; lagoon system; activated sludge (complex)
- **Recommended for Nigeria:** Storage lagoons (lined) with periodic controlled discharge to agricultural land (land application as liquid fertiliser — avoids complex effluent plant; requires farmer off-take agreements)
- Require LASEPA discharge permit even for land application

---

## 6. Site Layout and Civil Design

### 6.1 Site Requirements

| Area | Size | Notes |
|---|---|---|
| Reception hall + tipping floor | 5,000 m² (building) | Enclosed; concrete slab |
| MBT hall | 2,500 m² | Adjacent to reception |
| Digester tanks (3 × 20m diameter) | 3 × 500 m² = 1,500 m² | Requires 30m clearance between each |
| Biogas storage | 400 m² | Low-profile membrane dome |
| Gas treatment + engine room | 1,200 m² | Engine enclosures + gas treatment skid |
| Digestate processing hall | 1,500 m² | Dewatering + compost hall |
| Compost maturation area | 5,000 m² | Open or covered windrow area |
| Site infrastructure, roads, parking | 3,000 m² | Internal roads; truck access |
| Buffer zone | Perimeter 10m minimum | Odour setback from site boundary |
| **Total site area** | **~5.5 hectares minimum** | Includes all above + buffer |

**Land availability:** Agbara Industrial Estate has brownfield plots available 3–8 hectares. LFTZ has available land within zone boundary. Abuja Gosa vicinity requires acquisition from AEPB/FCT Authority.

### 6.2 Key Civil Design Considerations

**Foundation:** Digesters require piled foundations to spread 2,800-tonne water-filled load. Pile depth dependent on ground investigation. Agbara area: laterite soils over granite; pile depth ~8–12m.

**Containment:** All liquid areas (digesters, slurry tanks, effluent lagoons) must have secondary containment bunds (100% of vessel volume + 25% freeboard). Lagos flood risk: design drainage system for 1-in-50-year storm event.

**Road access:** 10-tonne axle MSW trucks require reinforced access roads. Minimum 6m internal road width for truck + truck passing. Roundabout or straight drive-through design for reception hall.

**Grid connection:** 11kV cable to nearest IKEJA/IBEDC sub-station or direct wire to Agbara Industrial Estate main LV distribution point.

---

## 7. Equipment Supply and Local Content

### 7.1 Recommended Equipment Suppliers

| Item | Supplier | Country | Lead time |
|---|---|---|---|
| Shredder (primary + secondary) | Lindner (Austria) or Doppstadt (Germany) | Import | 16–24 weeks |
| Trommel screen | Komptech or Kiverco | Import | 12–16 weeks |
| AD digester (concrete) | BioConstruct GmbH (Germany) | Import + local civil | 20–28 weeks |
| AD digester (steel tank) | Weltec Biopower (Germany) | Import + assembly | 16–24 weeks |
| Biogas holder (membrane) | Evonik / Graft Polymer (Germany) | Import | 12–16 weeks |
| Gas engines | INNIO Jenbacher (via Clarke Energy Nigeria) | Import | 16–24 weeks |
| Screw press dewatering | Huber Technology (Germany) | Import | 14–20 weeks |
| Gas treatment (H₂S removal) | Multiple suppliers; fabricate locally with imported media | Local/import | 8–12 weeks |
| Compost turner | Allu (Finland) or local fabrication | Import/local | 8–12 weeks |

### 7.2 Local Content Opportunities

Per NOGICD requirements and to reduce CAPEX:
- Civil works (concrete structures, roads, drainage): Julius Berger or Arab Contractors Nigeria
- Electrical installation (LV): Nigerian electrical contractors
- Piping (HDPE, mild steel): Fabricate in Nigeria (pipe suppliers Lagos industrial area)
- Composting windrow site: Full local construction and equipment sourcing

Local content CAPEX reduction vs. full import: 12–18% of total CAPEX.

---

*Document version 1.0 — March 2026*
