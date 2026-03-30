# P6-03 — Feedstock and Resource Assessment: WWTP Biogas
*Last updated: March 2026 | Part of: 02-projects/P6-WWTP-Biogas*

---

## 1. Feedstock Characterisation

### 1.1 Sewage Sludge as Feedstock

WWTP biogas projects are unique: the feedstock (sewage sludge) is a by-product of the WWTP's primary service function (wastewater treatment). Unlike LFG or MSW-AD, the developer does not contract for feedstock delivery — it is generated continuously by the WWTP's treatment processes.

**Sludge types digested:**

| Sludge type | Source | Characteristics | Biogas yield |
|---|---|---|---|
| Primary sludge | Primary settlement tanks | High fat, oil, grease content; good biogas yield | High: 0.35–0.55 Nm³ CH₄/kg VS |
| Secondary (WAS) | Biological treatment (activated sludge) | Microbial biomass; lower yield; harder to digest | Lower: 0.20–0.30 Nm³ CH₄/kg VS |
| Mixed sludge (primary + secondary) | Co-digestion (most common) | Intermediate yield | Medium: 0.25–0.40 Nm³ CH₄/kg VS |
| Thickened sludge | Post-thickener; 4–8% TS | Concentrated; more biogas per m³ | Same yield/kg VS; higher throughput |

**Nigerian WWTPs:** Most Nigerian large WWTPs (Ojota, Abuja Central) use activated sludge secondary treatment → generate mixed primary + secondary sludge. Some have gravity thickeners but dewatering capacity is often limited.

### 1.2 Nigerian Sewage Characteristics

Nigerian sewage has notably different characteristics from European sewage, affecting biogas yield:

**Why Nigerian sewage generates proportionally less biogas per m³:**
- Lower BOD loading per capita (less food waste in sewage; much food waste composted informally or thrown)
- Higher dilution: Infiltration into sewer systems (many old sewer systems) dilutes sewage
- Partly septic in collection system (pre-digested by the time it reaches WWTP → less substrate available)

**Why Nigerian sewage biogas has higher CH₄ content:**
- High-temperature climate (Lagos 26–30°C ambient; Abuja 25–35°C): Warmer temperatures accelerate methanogenesis in sewer and digester
- CH₄ content typically 60–68% (vs. 55–62% for European temperate climate WWTPs)

**Grease trap waste as co-feedstock:**
Lagos and Abuja have large restaurant, hotel, and food service sectors generating grease trap waste (high FOG — fats, oils, grease content). Co-digesting grease trap waste with sewage sludge:
- Increases biogas yield by 30–60%
- Provides additional gate fee revenue
- FOG biogas yield: 0.8–1.0 Nm³ CH₄/kg VS (very high)
- FOG content in Nigerian septic tank/grease trap waste: 15–40% FOG

**Include grease trap co-digestion in design basis** at all WWTP sites — market is available; no competing processor exists.

---

## 2. Biogas Generation Assessment

### 2.1 Assessment Methodology

WWTP biogas potential is estimated from:
1. **Influent wastewater characterisation** (BOD, COD, TS, VS, flow rate)
2. **Sludge production modelling** (standard conversion factors from BOD/COD removal)
3. **Existing digester performance** (where digesters exist; actual gas production measured)
4. **BMP testing** (for grease trap co-digestion addition)

### 2.2 Biogas Estimation for Priority Sites

**Step 1: Sludge production from wastewater treatment**

```
Sludge production from BOD removal:
  Primary sludge: 0.4–0.6 kg TS per kg BOD removed in primary
  Secondary sludge: 0.8–1.2 kg TS per kg BOD removed in secondary (activated sludge)

For Abuja Central WWTP (50,000 m³/day design; actual ~35,000 m³/day):
  Influent BOD: 200 mg/L (typical Nigerian urban)
  Daily BOD load: 200 × 35,000 × 10⁻⁶ = 7,000 kg BOD/day
  Primary BOD removal (40%): 2,800 kg/day
  Secondary BOD removal (55%): 3,850 kg/day
  Primary sludge: 2,800 × 0.5 = 1,400 kg TS/day
  Secondary sludge: 3,850 × 1.0 = 3,850 kg TS/day
  Total sludge: 5,250 kg TS/day → at 5% TS: 105 m³/day sludge
```

**Step 2: Biogas yield from sludge digestion**

```
Mixed sludge VS content: 70% of TS
VS = 5,250 × 0.70 = 3,675 kg VS/day

VS destruction in digester (mesophilic; 25-day HRT): 50–55% typical
VS destroyed = 3,675 × 0.52 = 1,911 kg VS/day

Biogas yield: 0.35 Nm³ CH₄/kg VS destroyed (mixed sludge conservative)
CH₄ = 1,911 × 0.35 = 669 Nm³ CH₄/day

Total biogas at 63% CH₄:
669 / 0.63 = 1,061 Nm³ biogas/day
```

**Step 3: Add grease trap co-digestion (20 m³/day at 25% FOG)**

```
FOG load: 20 m³/day × 900 kg/m³ × 25% FOG = 4,500 kg FOG/day
VS from FOG: 4,500 × 0.98 = 4,410 kg VS/day (FOG is almost all VS)
CH₄ from FOG: 4,410 × 0.80 Nm³ CH₄/kg VS = 3,528 Nm³ CH₄/day

Total CH₄ after co-digestion: 669 + 3,528 = 4,197 Nm³ CH₄/day
Total biogas: 4,197 / 0.64 = 6,558 Nm³/day
```

**This shows grease trap addition transforms the project from 500 kW to potentially 2+ MW.** Without grease trap, WWTP biogas alone supports 500 kW; with grease trap co-digestion, up to 2 MW becomes viable at the same site.

### 2.3 Summary Table — Priority WWTP Sites

| WWTP | Design flow (m³/day) | Actual flow | Sludge biogas (Nm³/day) | With grease trap (Nm³/day) | CHP (no FOG) | CHP (with FOG) |
|---|---|---|---|---|---|---|
| Abuja Central | 50,000 | ~35,000 | 1,000–1,500 | 4,000–7,000 | 250–400 kW | 1.0–1.8 MW |
| Ojota WWTP Lagos | 25,000 | ~12,000 | 400–700 | 1,500–3,000 | 100–180 kW | 400–700 kW |
| Kano Central | 40,000 | ~20,000 | 600–900 | 2,000–4,000 | 150–230 kW | 500–1,000 kW |

**Financial model recommendation:**
- Model Abuja Central with grease trap co-digestion as base case (1.0 MW minimum)
- Ojota Lagos as standalone WWTP biogas (250 kW) without grease trap initially

---

## 3. Digester Condition Assessment

### 3.1 Assessment Protocol

Before any financial commitment to a WWTP biogas project, a thorough **digester condition survey** is mandatory. Existing Nigerian WWTP digesters are typically 20–40 years old, poorly maintained, and may have structural defects.

**Condition survey scope:**

| Assessment item | Method | Issue if fails |
|---|---|---|
| Digester structural integrity | External inspection + internal CCTV/ROV | Cracking, leakage → full replacement required |
| Gas dome / cover condition | Visual inspection | Gas loss; replacement needed |
| Heating coil integrity | Pressure test | Coil leakage → digester temperature drops; lower biogas yield |
| Mixing system | Operational test | Poor mixing → zones of stagnation; lower VS destruction |
| Gas piping condition | Pressure test + CCTV | Gas leakage to atmosphere (safety risk; methane emissions) |
| Digester lining | Core sample + thickness gauge | Leakage to groundwater; environmental liability |
| Current gas production | 30-day portable gas meter test | Actual gas volume vs. theoretical; calibrates model |
| Sludge age/quality | Sample analysis: TS, VS, pH, ammonia | High ammonia (FAN inhibition) → lower biogas yield |

**Cost of condition survey:** USD 20,000–50,000 per WWTP.

**Likely finding for Nigerian WWTPs:** Most digesters will require rehabilitation works as part of the project scope:
- Gas dome replacement: USD 30,000–80,000 per unit
- Heating coil replacement: USD 20,000–50,000
- Mixer replacement/upgrade: USD 30,000–60,000

**Include digester rehabilitation in EPC scope.** The CAPEX in P6-06 includes rehabilitation budget.

### 3.2 Digester Capacity Check

Existing digester volume may not be sufficient to handle the sludge load after grease trap co-digestion addition.

**Hydraulic Retention Time (HRT) check:**
```
Current digester volume (Abuja Central estimated): 2 × 1,500 m³ = 3,000 m³
Current sludge feed: 105 m³/day + 20 m³ grease trap = 125 m³/day
HRT = 3,000 / 125 = 24 days → Acceptable (target 20–30 days)

If grease trap input increases to 50 m³/day:
HRT = 3,000 / 155 = 19 days → Borderline; may need additional digester volume
```

If existing digester volume is insufficient: Include new supplementary digester as EPC scope item (add 500–1,000 m³ digester volume; approximately USD 400,000–700,000).

---

## 4. Gas Quality Assessment

### 4.1 WWTP Biogas vs. LFG Comparison

| Parameter | WWTP biogas | LFG (Olusosun) | Implication |
|---|---|---|---|
| CH₄ content | 60–68% | 48–55% | Better engine efficiency |
| H₂S | 100–3,000 ppm | 100–250 ppm | Higher H₂S → more treatment needed |
| Siloxanes | Trace–low (< 5 mg/Nm³) | Moderate (5–25 mg/Nm³) | Lower siloxane treatment requirement |
| CO₂ | 30–38% | 42–50% | Cleaner gas |
| N₂ | 1–3% | 2–8% | Lower N₂ (less air ingress from closed digester) |

**WWTP biogas has lower siloxane content than LFG** — a significant advantage. Siloxane removal activated carbon is not required (or minimal), reducing OPEX.

**WWTP biogas H₂S is potentially higher** — Lagos and Abuja WWTPs receiving septic tank waste or industrial discharge may see 1,000–3,000 ppm H₂S. Biological desulphurisation in the gas dome + iron sponge polishing is mandatory.

### 4.2 Gas Sampling Protocol

Prior to finalising gas treatment design:
1. Install temporary gas sampling ports on digester dome
2. Sample weekly for 4 weeks: H₂S, CH₄, CO₂, siloxanes, moisture
3. If H₂S > 500 ppm consistently: Include secondary activated carbon (impregnated KI) polishing stage in design
4. If CH₄ < 55%: Investigate sludge quality; consider VS loading increase via grease trap co-digestion

---

## 5. Grease Trap Co-Digestion — Market Assessment

### 5.1 Grease Trap Waste Supply

Lagos has ~3,000 restaurants, 200 hotels, and thousands of food establishments generating grease trap waste. Current disposal: collected by tanker trucks; disposed illegally at roadsides or into drainage systems (major pollution problem).

**Grease trap waste supply model (Abuja):**
- Hotels (50 large hotels in FCT): 500–1,000 litres grease trap waste/week each
- Restaurants (government/embassy areas): 200–500 litres/week each
- Total Abuja grease trap supply: 50,000–100,000 litres/day available
- Plant accepts: 20,000–50,000 litres/day (20–50 m³/day)

**Gate fee for grease trap waste:**
- Current disposal cost to waste generators: NGN 5,000–8,000 per tanker (3,000-litre tanker) = NGN 1,700–2,700/m³
- Gate fee at WWTP AD: NGN 1,500–2,000/m³ (competitive with current disposal)
- Annual gate fee (20 m³/day at NGN 2,000/m³): NGN 14,600,000 = USD 9,125/year

Grease trap gate fee is modest — the primary benefit of co-digestion is additional biogas generation (not gate fee revenue).

---

*Document version 1.0 — March 2026*
