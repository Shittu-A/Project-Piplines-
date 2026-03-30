# P5-02 — Technical Design and Equipment: Food Waste AD
*Last updated: March 2026 | Part of: 02-projects/P5-FoodWaste-AD*

---

## 1. Design Basis

**Reference project:** Brewery anchor model; 300 t/day total input (200 t/day brewery spent grain + effluent; 100 t/day market/commercial waste)
**Installed CHP capacity:** 1.5–2.0 MW
**Location reference:** Adjacent to Nigerian Breweries Ibadan or Guinness Nigeria Lagos (within 5 km)
**Design life:** 20 years

---

## 2. Reception and Pre-Treatment System

### 2.1 Brewery Spent Grain Reception

Spent grain is transported from brewery as either:
- **Slurry pipeline** (if brewery is adjacent, < 1 km): Pressurised HDPE slurry line direct from brewery; most efficient
- **Tanker trucks** (if > 1 km distance): 20–30 m³ tanker trucks; 5–10 trucks/day at 200 t/day

**Reception infrastructure:**

| Item | Specification |
|---|---|
| Pipeline inlet (if adjacent) | DN200 HDPE; pressure-rated; sampling port at inlet |
| Tanker receiving bay | 2 × tanker connection points; 50 m³ reception pit |
| Reception pit | Stainless steel; agitated; level control |
| Pre-screening | 50mm wedge wire screen (remove any packaging; grass; stones) |
| Grain grinder | Hammer mill or rotary cutter: reduces grain particle size to < 25mm for pumpability |
| Transfer pump | Twin-screw pump (handles fibrous material); 10–20 m³/hr |

### 2.2 Brewery Effluent Reception

| Item | Specification |
|---|---|
| Pipeline connection | Gravity or pumped from brewery ETP balance tank |
| Effluent balance tank | 500–1,000 m³ tank (1–2 day buffer; allows brewery production fluctuations) |
| Flow meter | Magnetic flow meter; DN150; fiscal meter for gate fee billing |
| pH adjustment | Caustic soda addition if effluent is too acidic (< pH 5.5); NaOH dosing pump |

### 2.3 Market Waste Reception

| Item | Specification |
|---|---|
| Receiving hall | Open-sided covered structure; 500 m² |
| Bag-ripping machine | Removes polythene bags from market organic waste |
| Manual sorting conveyor | 20m belt conveyor; 4–6 sorters remove plastic, glass, inerts |
| Size reduction | Slow-speed shredder; 15–25mm output (suitable for pump feeding) |
| Slurry mixing tank | 30 m³ stainless; water addition to achieve 12% TS; submersible mixer |

---

## 3. Anaerobic Digestion System

### 3.1 Digester Selection

**Recommendation: CSTR wet digestion (10–14% TS)**

Food waste at this moisture content (spent grain 15–25% TS; effluent < 1% TS; market waste 10–15% TS) blends to approximately 8–12% TS after mixing — exactly the right range for wet CSTR digestion.

| Parameter | Value |
|---|---|
| Number of digesters | 2 × CSTR (allows N-1 operation) |
| Volume per digester | 3,500 m³ each (7,000 m³ total) |
| Diameter | 22m |
| Wall height | 9.5m |
| HRT | 23 days at 300 t/day input + water addition |
| OLR | 3.5 kg VS/m³/day (within stable range) |
| Temperature | 37°C (mesophilic); controlled by CHP hot water |
| Mixing | Slow-speed propeller mixer + recirculation pump (to homogenise fibrous spent grain) |

**For spent grain at high proportion (> 60% of VS):** Consider plug-flow or tunnel digester (handles fibrous materials better than CSTR). Hybrid: CSTR for effluent + liquid stream; plug-flow for solid spent grain; combine gas streams.

### 3.2 Ammonia Management

High-protein brewery spent grain releases NH₄⁺ during digestion. At > 3,000 mg/L free ammonia nitrogen (FAN): severe inhibition.

**Ammonia management strategy:**
1. **Co-digestion ratio**: Spent grain (high N) + brewery effluent + market waste (lower N) → dilutes ammonia
2. **Optimal C:N ratio**: Target 20–25:1 in feed blend (spent grain alone is 30–50:1; market waste is 15–20:1)
3. **Hydraulic dilution**: Add process water if necessary; maintain HRT > 20 days
4. **Thermophilic option**: 55°C thermophilic AD tolerates higher ammonia; consider if mesophilic inhibition detected during commissioning

**Ammonia monitoring:** Online NH₄⁺ monitor in each digester; alarm at > 2,500 mg/L; automatic feed rate adjustment.

---

## 4. Gas Treatment System

### 4.1 H₂S Management

Food waste AD biogas from protein-rich feedstock (brewery spent grain, meat waste) has H₂S in range 300–2,000 ppm.

**Treatment train:**
1. **Biological desulphurisation** (in-digester air micro-dosing): 300–2,000 → 100–400 ppm
2. **Iron sponge lead-lag vessels**: 400 → < 50 ppm
3. **Optional KI impregnated activated carbon guard bed**: Final polishing to < 20 ppm (if brewery has high H₂S from protein-rich yeast waste)

### 4.2 Biogas Storage

| Parameter | Specification |
|---|---|
| Type | Double-membrane low-pressure gas holder |
| Volume | 2,000 m³ (24-hour buffer at design gas production) |
| Pressure | 5–20 mbar |

24-hour storage is important for food waste AD because:
- Brewery shutdowns create gas production gaps
- Market waste deliveries are daytime-only (nighttime gap)
- Engine maintenance windows

### 4.3 Gas Conditioning

Same as P4/P6: H₂S removal → chiller/dryer → gas analyser → engine inlet.

**Food waste specific addition:** Check for terpenes and other VOCs from citrus fruit waste in market waste stream. At high concentrations, VOCs can damage engine exhaust valves. Run periodic Tenax tube VOC sampling during first operational year; activate carbon polishing if VOCs > 100 mg/Nm³ total.

---

## 5. CHP Engine and Heat Recovery

### 5.1 Engine Configuration

**Reference (1.5 MW net output):**
- 1 × Jenbacher J420 GS-A (1,499 kW at ISO; 1,425 kW derated at Ibadan elevation/temperature)
- 1 × Jenbacher J320 GS-A (1,063 kW) — as second unit for N-1 redundancy

Or: 2 × Caterpillar G3516B via Mantrac Nigeria (1,500 kW each) — Mantrac has stronger on-ground service support in Ibadan than Clarke Energy.

**Total installed:** ~2.5 MW; net at N-1 = 1.5 MW (one engine for maintenance)

### 5.2 CHP Heat to Brewery

**Available heat:**
- Per J420: 500 kW jacket water heat
- 2 engines: 1,000 kW heat available
- Brewery heat demand: 2,000–5,000 kW (process steam for brewing, pasteurisation)
- CHP provides 20–50% of brewery thermal demand

**Heat integration design:**
- Jacket water circuit at 90°C flow, 80°C return
- Heat exchanger at battery limit: developer side → brewery process hot water system
- Heat meter at boundary: Fiscal grade (for heat supply agreement billing)
- Developer does not enter brewery process area (safety; operational boundary)

**Value of heat:** At Nigerian diesel equivalent (NGN 1,200/litre; 10 kWh/litre):
```
1,000 kW × 8,059 hr × 0.10 USD/kWh thermal = USD 805,900/year heat value
But not all heat can be absorbed by brewery continuously
Conservative: 500 kW average × 8,059 hr × USD 0.05/kWh = USD 201,475/year
```

Heat supply agreement with brewery: USD 0.04–0.06/kWh thermal — additional revenue stream (or bundled into PPA negotiation as value-in-kind).

---

## 6. Digestate Management

### 6.1 Digestate Quality from Food Waste AD

Food waste + spent grain digestate is notably superior to MSW-AD digestate:

| Parameter | Food waste AD (brewery anchor) | MSW-AD (P4) |
|---|---|---|
| Heavy metals | Very low (< 50% of EU compost limits) | Variable; risk of exceedance |
| Nitrogen (N) | 3–6% DM | 1.5–3% DM |
| Phosphorus (P₂O₅) | 1.5–3% DM | 0.5–1.5% DM |
| Pathogen risk | Low (mesophilic; brewery pH management) | Low-Medium |
| Odour | Moderate — needs maturation | Higher odour (mixed waste) |
| Market price (biofertiliser) | NGN 8,000–15,000/tonne | NGN 3,000–6,000/tonne |

**Agricultural market for food waste digestate:**
- Ogun State and Oyo State have active smallholder farming
- Nigerian Breweries Ibadan is surrounded by cassava and vegetable farming
- Digestate biofertiliser replaces chemical fertiliser (Dangote/OCP granular urea) at competitive cost
- Potential to supply Oyo State agricultural cooperatives directly

### 6.2 Digestate Processing

| Stage | Process | Residence time | Output |
|---|---|---|---|
| Dewatering | Screw press (25% TS output) | 1 hour | Solid + liquid |
| Maturation/composting | Covered windrow at 40–50°C | 4 weeks | Mature compost |
| Bagging (optional) | 25 kg bags for retail | — | Packaged biofertiliser |

Annual biofertiliser production: ~20 t/day × 365 = 7,300 tonnes/year.

---

## 7. Site Requirements

| Element | Requirement |
|---|---|
| Site area | 3.0–4.0 hectares |
| Location | Within 5 km of anchor brewery; periurban |
| Road access | Sealed road for 10-tonne tanker trucks |
| Water supply | Borehole; 200 m³/day process water + potable |
| Grid connection | 11kV; direct wire from generator to brewery; separate DISCO meter for grid standby |
| Security | CCTV + guards; controlled waste in = controlled waste out |

**Recommended location for Ibadan brewery anchor:**
- Oyo State; Akinyele area (5–8 km from NB Ibadan; road access; agricultural hinterland for digestate)
- Industrial land available at lower cost than Lagos
- State government support potential (Oyo State agribusiness investment promotion)

---

*Document version 1.0 — March 2026*
