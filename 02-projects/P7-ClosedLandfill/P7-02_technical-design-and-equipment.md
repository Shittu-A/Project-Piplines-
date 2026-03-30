# P7-02 — Technical Design and Equipment: Closed Landfill
*Last updated: March 2026 | Part of: 02-projects/P7-ClosedLandfill*

---

## 1. Design Basis

**Reference project:** Solous 1+2 combined; flare-primary with small CHP (500 kW in Phase 1; declining to flare-only by Year 10)
**Gas resource:** 436 Nm³/hr CH₄ at COD; declining ~9%/year
**Total LFG at COD:** ~900 Nm³/hr LFG (at 50% CH₄)
**Design life:** 15 years (carbon primary) + 5 years flare-only = 20 years total

P7 technical design is simpler than P1 LFGE because:
- Smaller scale (< 1 MW vs. 5–15 MW)
- No MBT or pre-treatment (gas only)
- No active waste operations on site (fewer safety constraints)
- Well field design simpler (shallower; less need for optimisation)

---

## 2. Gas Extraction System

### 2.1 Vertical Extraction Wells

**Shallow well design for closed landfill:**

| Parameter | Specification | Difference from P1 |
|---|---|---|
| Well depth | 8–12m (60% of waste body depth) | Shallower than P1 (15–25m) |
| Casing diameter | 150mm HDPE perforated | Same |
| Well spacing | 30–40m (tighter than P1; closed surface enables more uniform drawdown) | Closer than P1 |
| Cap with flow control valve | Yes | Same |
| Condensate drain | 20mm HDPE at base | Same |

**Number of wells:**
- Solous 1 (surface area ~12 hectares): 15–20 wells
- Solous 2 (surface area ~10 hectares): 12–18 wells
- Total: 27–38 wells
- Phased installation: Phase 1 (20 wells on highest-emission zones); Phase 2 (additional 15 wells after 12 months)

**Installation challenges at Solous:**
- Informal settlement encroachment in buffer zone: Exclude inhabited areas; engage LAWMA on buffer zone re-clearance
- Surface subsidence: Closed landfill settles 2–5%/year; allow for differential settlement in piping design
- Accessibility: Closed landfill cover may be soft or vegetated; use lightweight tracked drill rig

### 2.2 Gas Collection Headers

Same HDPE network design as P1, but smaller diameter (75–100mm HDPE for smaller gas volumes):
- Main header: 100mm HDPE
- Sub-headers: 75mm
- Condensate pots at low points
- Support for differential settlement: Flexible couplings every 20m

### 2.3 Blower Station

| Parameter | Specification |
|---|---|
| Blower capacity | 1,200 Nm³/hr (130% of COD design LFG flow) |
| Configuration | Single blower + standby (N+1) |
| Drive | 7.5–11 kW electric motor; VFD-controlled |
| Vacuum | −5 to −20 cmH₂O (adjustable) |
| O₂ monitoring | Continuous O₂ monitor at blower inlet; alarm at 2%; trip at 3% |

**Lower capacity blower than P1** due to smaller gas volumes. Use proven centrifugal blower (Roots-type acceptable for this scale).

---

## 3. Gas Treatment System

### 3.1 H₂S Removal

Closed landfill H₂S is generally lower than active landfill (50–200 ppm vs. 100–300 ppm). Iron sponge single vessel sufficient (no lead-lag needed at this gas volume):

| Parameter | Specification |
|---|---|
| Vessel | Single iron sponge vessel (stainless steel) |
| Volume | 0.8–1.2 m³ |
| Media life | ~8–12 weeks (lower H₂S loading than P1) |
| Outlet H₂S | < 50 ppm |

### 3.2 Moisture Removal

- Condensate knockout vessel (vertical; stainless steel; auto-drain)
- Refrigeration chiller optional at this scale (gas flow < 1,000 Nm³/hr)
- Water trap at blower discharge adequate for small projects

### 3.3 Siloxane Treatment

Closed landfill siloxane content is lower than active landfill (consumer products mostly decomposed in 15–25-year-old waste). At < 5 mg/Nm³ Si: No dedicated activated carbon needed.

Monitor siloxanes quarterly in Year 1; if consistently < 3 mg/Nm³: continue without treatment. If > 5 mg/Nm³: Add activated carbon guard bed (USD 20,000–30,000).

---

## 4. Enclosed Ground Flare

The enclosed flare is the **primary gas destruction device** for P7 — required for:
- All gas during engine downtime or maintenance
- Gas with CH₄ < 35% (below engine minimum)
- Gas with O₂ > 1.5% (safety exclusion from engine)
- Night-time operation when engine is not running (if engine part-load hours only)

**Flare specification:**

| Parameter | Specification |
|---|---|
| Type | Enclosed ground flare (no visible flame; compliant with LASEPA) |
| Capacity | 1,500 Nm³/hr LFG (125% of blower maximum) |
| Combustion temperature | ≥ 850°C (per AMS-III.G requirement for 98% DRE) |
| Flame monitoring | Continuous thermocouple at 850°C level; auto re-ignition |
| H₂S inlet limit | 500 ppm (design; iron sponge reduces to < 100 ppm before flare) |
| Auto-ignition | Spark ignition on gas detection; pilot flame maintained |
| Safety | Flame arrestor at inlet; manual emergency isolation |
| Noise | < 65 dB at 50m (enclosed design is quiet) |
| Foundation | Concrete pad; minimum 30m from any structure |

**Flare is the backup and low-quality gas device — all carbon credits from gas destroyed in flare count under AMS-III.G.**

VCS AMS-III.G requires the flare achieves ≥ 98% destruction removal efficiency (DRE):
- Demonstrated by combustion temperature > 850°C
- Manufacturer provides DRE certification (CE-marked enclosed flare with certified DRE ≥ 98%)
- Annual temperature data logging proves continuous compliance

---

## 5. CHP Engine (Phase 1)

### 5.1 Engine Selection

At 500 kW scale (Phase 1), with declining resource:

**Recommended: 1 × Caterpillar G3516 (via Mantrac Nigeria)**
- 1.6 MW nameplate; operating at 500 kW on available gas (part-load)
- Alternative: 1 × INNIO Jenbacher J320 (1.0 MW; operating at 500 kW part-load)

**Part-load operation strategy:**
- Engine can operate at 50–70% of rated capacity
- At 500 kW output from 1.0 MW J320: Acceptable; electrical efficiency drops to ~36%
- As gas resource declines: Reduce engine hours (6–8 hrs/day peak demand times only); flare balance
- When engine operating hours < 2,000/year (declining gas): Decommission engine; switch to flare-only

**Engine decommissioning plan (Year 8–10):**
- Engine ownership remains with developer (residual value)
- Resell engine to second-hand market (Mantrac accepts used engines; active resale market in Nigeria)
- Flare continues operating; carbon credits continue

### 5.2 Electrical Offtake for Phase 1 CHP

At 500 kW scale, target offtake options near Solous 1+2:
- Solous area, Alimosho LGA: Residential electricity demand; Ikeja Electric (IKEDC) serves the area
- Direct industrial PPA: Difficult at 500 kW (too small for most industrial offtakers)
- IKEDC injection: Inject into IKEDC LV distribution (wheeled supply via eligible customer framework)
- Preferred: Small captive industrial user within 2 km (e.g., cold storage facility, bottling plant, logistics centre)

Revenue from 500 kW Phase 1 CHP:
```
500 kW × 5,000 hr/year (part-time operation) × USD 0.09/kWh = USD 225,000/year
(Only Years 1–8; declining to USD 90,000 by Year 5)
```

---

## 6. Infrastructure and Site Requirements

### 6.1 Site Layout

Solous 1+2 closed sites require minimal new infrastructure:
- LAWMA buffer zone around sites is available
- Small fenced compound (0.5 ha) for: blower station, gas treatment, flare, engine (if installed)
- Control room: Portakabin-type (no permanent structure needed on closed waste body)
- LAWMA gate: Use existing LAWMA boundary fence; install separate inner fence for P7 compound

### 6.2 Site Access

Access road from nearest LAWMA entrance to project compound. Solous sites are in Alimosho LGA:
- Road access: Generally accessible from LASU-Isale Oja road
- Distance from LAWMA Alimosho depot: ~2 km

### 6.3 Surface Cover Repair

As part of project development:
- Map surface emissions (see P7-03 surface survey)
- Repair areas with high O₂ / air ingress:
  - Apply 300mm compacted clay layer + geomembrane patches at highest-O₂ zones
  - Grass/vegetation establishment to reduce surface erosion and cracks
- Surface cover repair budget: USD 80,000–150,000 (included in CAPEX)

**Improved cover reduces O₂ ingress → improves CH₄ quality → more hours available for engine operation**

---

## 7. Equipment Summary

| Equipment | Specification | Cost (USD) |
|---|---|---|
| Extraction wells (30 wells) | 150mm HDPE; 10m depth | USD 90,000 |
| Gas collection headers | 100mm HDPE; ~2 km total | USD 25,000 |
| Condensate pots | Stainless steel; 5 units | USD 10,000 |
| Blower station (×2; N+1) | 1,200 Nm³/hr; 11 kW each | USD 35,000 |
| Gas treatment skid | H₂S iron sponge + moisture trap | USD 45,000 |
| Enclosed ground flare | 1,500 Nm³/hr; auto-ignition | USD 120,000 |
| Gas monitoring (CH₄, O₂, H₂S, flow) | Endress+Hauser + Vaisala | USD 60,000 |
| CHP engine (1 × J320; Phase 1 only) | Via Clarke Energy | USD 450,000 |
| Electrical BOP (switchgear, cable) | 11kV connection | USD 120,000 |
| Container control room + site civil | Compound, roads, fencing | USD 80,000 |
| Surface cover repair | Clay + geomembrane | USD 120,000 |
| **Total equipment + civil** | | **USD 1,155,000** |

Total CAPEX including development and financing: USD 2.5–3.5M (P7-06).

---

*Document version 1.0 — March 2026*
