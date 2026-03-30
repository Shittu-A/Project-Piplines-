# P6-02 — Technical Design and Equipment: WWTP Biogas
*Last updated: March 2026 | Part of: 02-projects/P6-WWTP-Biogas*

---

## 1. Design Basis

**Reference project:** Abuja Central WWTP; 1.0 MW CHP (including grease trap co-digestion)
**Feedstock:** Sewage sludge (35,000 m³/day actual influent) + 30 m³/day grease trap
**Design life:** 20 years
**Configuration:** Retrofit to existing anaerobic digesters; new downstream gas handling + CHP

WWTP biogas projects are **retrofit projects** — the most significant existing asset (anaerobic digesters) is already in place. Design work focuses on:
1. Digester rehabilitation and upgrade
2. New gas collection and storage system
3. Gas treatment (H₂S removal, drying)
4. New CHP engine-generator module
5. Electrical connection to WWTP LV distribution board

---

## 2. Digester Rehabilitation

### 2.1 Works Scope

**Based on typical condition of Nigerian WWTP digesters after 20–30 years:**

| Work item | Specification | Cost estimate (USD) |
|---|---|---|
| Gas dome replacement | Stainless steel or aluminium floating gas dome; full perimeter seal | USD 60,000–100,000 per digester |
| Gas dome membrane | Double-membrane gas holder integrated with new dome | Included |
| Heating coil replacement | HDPE or stainless steel spiral heating coils; connected to new CHP hot water circuit | USD 30,000–50,000 per digester |
| Mixing system upgrade | New submersible mixer (Grundfos or ABS); 3–5 kW motor | USD 25,000–40,000 per digester |
| Gas manifold replacement | New HDPE or stainless steel manifold; individual digester valves | USD 15,000–25,000 |
| Safety valve replacement | Pressure relief valves; flame arrestors; H₂S monitors | USD 10,000–15,000 |
| Digester structural repair | If cracks or lining damage found: polyurethane injection or re-lining | USD 0–150,000 (condition dependent) |
| **Total rehabilitation (2 digesters)** | | **USD 300,000–700,000** |

Rehabilitation cost is highly condition-dependent. Allocate USD 500,000 in CAPEX with 20% contingency.

### 2.2 Additional Digester Volume (if required)

If sludge + grease trap volume exceeds current digester capacity (HRT < 20 days):
- Add 1 × new digester: 1,000–2,000 m³ reinforced concrete; Weltec steel tank or in-situ concrete
- Cost: USD 400,000–800,000
- Timeline: 6–8 months construction (can be built while existing digesters are rehabilitated)

---

## 3. Gas Collection and Storage System

### 3.1 Gas Manifold

**Primary gas collection:**
- Each digester: New gas outlet pipe (DN100 stainless steel) with pressure relief valve + flame arrestor
- Manifold: Stainless steel header connecting all digesters to central gas collection point
- Flow meters: Thermal mass flow meter at each digester outlet (individual digester monitoring)
- Manual isolation valve per digester (for digester maintenance isolation)

**Gas holder:**

| Parameter | Specification |
|---|---|
| Type | Double-membrane low-pressure gas holder |
| Volume | 500–1,000 m³ (8–16 hours buffer at design flow) |
| Operating pressure | 5–15 mbar |
| Construction | Outer membrane (UV-resistant PVC-coated polyester); inner membrane (PE); steel base ring |
| Gas holder sizing | Minimum 8-hour buffer to allow engine load-following and maintenance windows |
| Location | Adjacent to digester compound; within WWTP boundary |
| Safety | H₂S and CH₄ gas detectors at gas holder; lightning protection; 15m exclusion zone from buildings |

### 3.2 Grease Trap Receiving Station

**New infrastructure for co-digestion:**

| Item | Specification |
|---|---|
| Tanker receiving bay | Concrete pad; 2 × tanker connection points; containment bund |
| Reception tank | 30 m³ stainless steel reception tank with submersible agitator |
| Screening | 6mm wedge wire screen; remove solid grit before pumping to digester |
| Dosing pump | Progressive cavity pump; variable speed; 1–5 m³/hr |
| Grease trap weighbridge | 20-tonne weighbridge for tanker weight-in/out (MRV; gate fee billing) |
| Odour control | Enclosed bay; forced ventilation to WWTP biofilter or separate treatment |

---

## 4. Gas Treatment System

### 4.1 Biological Desulphurisation (In-Digester)

**Recommended first step for WWTP biogas H₂S:**
- Micro-dosing of air (0.3–0.8% of biogas volume) into the digester gas phase
- Promotes sulphur-oxidising bacteria (Thiobacillus) on exposed digester surfaces
- Reduces H₂S from 1,000–3,000 ppm to 200–500 ppm without chemicals
- Cost: Compressed air inlet pipe + solenoid valve + O₂ monitor (USD 5,000–10,000)
- Operating cost: Negligible (compressed air; existing WWTP compressor)

### 4.2 Iron Sponge H₂S Polishing

| Parameter | Specification |
|---|---|
| Configuration | 2 × lead-lag vessels (stainless steel) |
| Media | Iron oxide-impregnated wood chips |
| Inlet H₂S (after bio-desulph) | 200–500 ppm |
| Outlet H₂S | < 50 ppm (engine spec for Jenbacher) |
| Vessel volume | 1.5–2.5 m³ per vessel |
| Media life | 4–8 weeks per vessel (dependent on H₂S loading) |
| Media disposal | Spent iron sponge: biohazard; dispose at licensed facility or regenerate off-site |

### 4.3 Gas Dryer

| Parameter | Specification |
|---|---|
| Type | Refrigeration chiller (to dewpoint −5°C) |
| Capacity | Full gas flow at design rate |
| Condensate | Drained to process water; no special treatment needed |
| Power consumption | 2–3 kW per 100 Nm³/hr gas capacity |

### 4.4 Gas Train Safety

Before entering CHP engine:
- **Flame arrestor** (bidirectional; ATEX rated) on engine gas supply line
- **Pressure regulation valve**: Maintain constant engine inlet pressure
- **Low-pressure switch**: Engine trip if gas pressure drops (digester issue)
- **CH₄ analyser**: Engine trip if CH₄ < 45% (e.g., if air ingress to digester)

---

## 5. CHP Engine-Generator

### 5.1 Engine Selection

**Reference project (1.0 MW, Abuja with grease trap):**

| Engine | Make/Model | Biogas suitability | Nigeria availability |
|---|---|---|---|
| Recommended | INNIO Jenbacher J320 GS-A (×1) | Excellent — dedicated biogas version | Clarke Energy Lagos |
| Recommended (1 MW+) | INNIO Jenbacher J420 GS-A | Excellent | Clarke Energy Lagos |
| Alternative | Caterpillar G3516 (via Mantrac) | Good — requires stricter gas quality | Mantrac Nigeria Lagos/Abuja |

For 1.0 MW reference:
- **1 × Jenbacher J420 GS-A** (1,499 kW nameplate; derated to 1,400 kW at Abuja altitude/ambient)
- Or **1 × Jenbacher J320 GS-A** (1,063 kW) + expansion provisions for second unit when grease trap programme matures

### 5.2 CHP Heat Recovery

**CHP heat output utilisation:**

| Heat application | Demand (kW) | Notes |
|---|---|---|
| Digester heating (2 digesters at 37°C) | 150–300 kW | Primary use; eliminates boiler fuel cost |
| WWTP building heating/hot water | 20–50 kW | Minor |
| Grease trap reception tank heating | 10–20 kW | To maintain pumpability in cooler months |
| Available heat surplus | 100–200 kW | Could be exported; no market at WWTP boundary |

**Net CHP efficiency at Abuja Central:**
- Engine input (biogas): 2,500 kW thermal
- Electrical output: 1,000 kW (40%)
- Heat to digesters: 300 kW (12%)
- Heat rejected (cooling tower): 1,200 kW (48%)
- Total useful energy: 1,300 kW from 2,500 kW input = **52% total efficiency**

CHP configuration eliminates the need for the WWTP's separate digester heating boiler (which burns diesel in most Nigerian WWTPs) — fuel cost saving to WWTP.

### 5.3 Generator and Electrical Configuration

| Component | Specification |
|---|---|
| Generator | Synchronous; brushless; 415V, 50Hz, 3-phase |
| Generator protection | Overcurrent, earth fault, loss-of-mains (LOM), reverse power |
| Electrical connection | CHP output to WWTP 415V LV distribution board (as embedded generator) |
| Import/export metering | Class 0.5 bidirectional meter at connection point |
| Anti-islanding | Type-tested relay per NERC/BS EN 50549 |
| Export to external grid | If biogas volumes support > 200 kW surplus: 11kV step-up transformer + DISCO connection |

---

## 6. Site Integration at WWTP

### 6.1 Siting Within WWTP Boundary

All new P6 infrastructure must be sited within the existing WWTP compound:
- Gas holder: Within digester area; minimum 15m from buildings
- CHP module: Containerised; locate near digester compound + WWTP main LV switchroom
- Grease trap receiving: Near WWTP gate; truck access from public road without entering treatment area
- Control room: May share with existing WWTP control room (SCADA integration)

**Access and security:**
- WWTP fence and security gate already exists — P6 uses existing security
- Separate sub-enclosure for gas handling area (additional inner fence + safety signs)

### 6.2 WWTP Operator Coordination

The CHP system must integrate with WWTP operations:
- Engine control system linked to WWTP SCADA (if exists) or standalone panel
- Engine auto-start/stop: Triggered by gas holder level (start when holder >40%; stop when <15%)
- Load following: Engine output reduced when WWTP demand drops at night
- WWTP operator training: 2-day training programme (Clarke Energy); refresher annually

---

## 7. Small-Scale Equipment Options for Smaller Sites

For Ojota Lagos (250 kW scale) or Kano (200 kW scale), smaller equipment applies:

| Item | 1 MW reference (Abuja) | 250 kW (Lagos) | 150 kW (Kano) |
|---|---|---|---|
| Engine | J420 (1,400 kW) | J320 (1,000 kW) at part load, or smaller | Caterpillar G3306 (150 kW) or MWM TCG2016 (130 kW) |
| Gas holder | 500–1,000 m³ | 150–300 m³ | 100–200 m³ |
| H₂S treatment | Iron sponge × 2 vessels | Iron sponge × 1 vessel | Single vessel |
| CHP heat | 300 kW heat to digesters | 100 kW | 60 kW |

For very small WWTP sites (< 150 kW), consider MWM or small Caterpillar biogas units available through local dealers.

---

*Document version 1.0 — March 2026*
