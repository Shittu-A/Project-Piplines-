# P3-03 — Feedstock and Resource Assessment: LFG to Transport Fuel
*Last updated: March 2026 | Part of: 02-projects/P3-LFG-Transport*

---

## 1. Resource Basis

P3 draws from the same LFG resource as P1 and P2 at Olusosun. The full LandGEM resource assessment is documented in P1-03. This document covers P3-specific considerations:
- P3 resource allocation vs. P1 and P2
- Gas quality requirements for CNG vehicle fuel
- Vehicle fuel demand calibration against P3 production capacity

---

## 2. P3 Resource Allocation at Olusosun

### 2.1 Three-Way Resource Split (P1 + P2 + P3 Co-located)

If all three project types are developed at Olusosun simultaneously:

| Project | LFG input | Purpose | Notes |
|---|---|---|---|
| P1 LFGE | 7,800 Nm³/hr | Electricity generation | 5 MW CHP |
| P2 RNG | 2,000 Nm³/hr | Industrial gas supply | NB Nigeria pipeline |
| P3 Transport | 1,500 Nm³/hr | CNG vehicle fuel | Station dispensing |
| **Total** | **11,300 Nm³/hr** | | |

Total of 11,300 Nm³/hr **exceeds P50 resource** (9,800 Nm³/hr from P1-03). Therefore:

**P1 + P2 + P3 simultaneously is NOT resource-feasible at P50.**

**Feasible combinations:**
- P1 alone: 7,800 Nm³/hr (within P50 9,800)
- P1 + P2: 9,800 Nm³/hr (exactly P50; marginal)
- P1 + P3: 9,300 Nm³/hr (within P50; feasible)
- **P2 + P3 (no P1 electricity):** 3,500 Nm³/hr (well within P90 7,200 Nm³/hr)
- **P3 standalone:** 1,500 Nm³/hr (well within P90)

**Development logic:** P3 is best developed either:
1. Standalone (1,500 Nm³/hr dedicated zone) — no conflict with P1 or P2
2. As a replacement for part of P1 capacity when P1 engines are offline for maintenance
3. At a separate landfill site (Kano Wudil, Abuja Gosa) — where P3 CNG targets the local fleet market

### 2.2 Dedicated P3 Zone at Olusosun

For standalone P3 at Olusosun:
- 15–18 wells dedicated to P3 (Section 3 waste area; mid-age waste 8–12 years)
- P50 gas from P3 zone: ~1,800 Nm³/hr
- P90 gas from P3 zone: ~1,350 Nm³/hr
- P3 design at 1,500 Nm³/hr: Between P90 and P50 — conservative P90 design provides buffer

### 2.3 Alternative Site: Kano Wudil

P3 at Kano Wudil (P1 active site):

| Parameter | Olusosun Lagos | Kano Wudil |
|---|---|---|
| LFG resource | P50 9,800 Nm³/hr | P50 4,200 Nm³/hr estimated |
| P3 allocation | 1,500 Nm³/hr | 1,000 Nm³/hr |
| CNG market | LAMATA BRT (600 buses); large Lagos fleet | Kano government fleet; Kano commercial buses |
| CNG price | USD 0.35–0.45/kg | USD 0.32–0.40/kg (lower income market) |
| Competing stations | Petrolex; MRS (Lagos) | Few CNG stations; first-mover advantage |
| P3 viability at Kano | Moderate | **High — first-mover; no competition** |

**Kano P3 first-mover opportunity:** Kano has minimal CNG dispensing infrastructure. If P3 is the first CNG station in Kano (serving Kano State government fleet, Dangote trucks passing through on Kano–Lagos corridor, intercity buses), it captures the entire Kano CNG market.

---

## 3. Gas Quality Requirements for Vehicle CNG

### 3.1 Vehicle Fuel Grade Requirements

CNG vehicle fuel must meet **ISO 15403 (Natural gas as a vehicle fuel)** and the **Nigerian CNG quality standard (SON)**:

| Parameter | ISO 15403 limit | P3 target | Risk |
|---|---|---|---|
| CH₄ minimum (%) | 90% | 96% (membrane output) | Low — exceeds minimum |
| H₂S maximum (ppm) | 5 ppm | 4 ppm (design) | Borderline; strong pre-treatment required |
| Total sulfur maximum (ppm) | 30 ppm | < 10 ppm | Low with iron sponge treatment |
| CO₂ maximum (%) | 3% | 2% (membrane output) | Low |
| O₂ maximum (%) | 0.2% | < 0.1% (post-deoxygenation) | O₂ scavenger catalyst required |
| N₂ maximum (%) | 5% | 1–2% | Low |
| Wobbe Index (MJ/Nm³) | 46–53 | ~50 | Compliant |
| Higher Heating Value | 34–40 MJ/Nm³ | ~38 MJ/Nm³ | Compliant |
| Moisture (dew point) | ≤ −10°C at dispenser | ≤ −20°C (design) | Compliant |

**Key difference from P2 industrial gas:** Vehicle CNG has stricter O₂ and sulfur limits than industrial boiler gas. Specifically:
- O₂ < 0.2%: Requires O₂ scavenger catalyst (P2 required O₂ < 1%; P3 requires < 0.2%)
- Total sulfur < 30 ppm: Iron sponge reduces H₂S; activated carbon polishes; but total sulfur test required
- Moisture: Refrigeration chiller must achieve −20°C dew point (same as P2)

**Vehicle engine warranty consideration:** Toyota (Hiace CNG) and Iveco (NGV commercial vehicles) specify CNG quality requirements that align with ISO 15403. Gas quality failure could void warranty — critical for fleet operator adoption.

### 3.2 Gas Quality Monitoring at Dispenser

In addition to P2-03 monitoring, P3 requires:
- **Real-time Wobbe Index meter** at dispenser (displays heating value per refuel)
- **Monthly independent lab test** of CNG at dispenser (not just at upgrading outlet)
- **Customer quality certificate:** Monthly quality report available to fleet operators (transparency builds trust)
- **Dispenser calibration:** Annual verification by SON metrology officer (commercial dispensing requires certified meter)

---

## 4. Vehicle Demand Assessment

### 4.1 Lagos CNG Vehicle Demand

Calibrating P3 production against actual addressable demand:

**LAMATA BRT fleet (80 buses near Olusosun):**
- Typical bus fuel consumption: 60–80 Nm³ CH₄/100 km
- Daily distance: 200 km/bus
- Daily CNG per bus: 130–160 Nm³ = ~60–70 kg CH₄
- 80 buses × 65 kg CH₄/day = **5,200 kg CH₄/day** from BRT alone

**Lagos commercial minibus (Danfo) — 500 vehicles:**
- 14-seat Toyota Hiace (bi-fuel); daily CNG: 8–12 kg CH₄
- 500 vehicles × 10 kg/day = **5,000 kg CH₄/day**

**Total addressable demand estimate (Year 3 of P3 operation, after fleet conversion):**
- LAMATA BRT 80 buses: 5,200 kg/day
- Commercial minibus 500 (partial): 5,000 kg/day
- Government fleet 200 vehicles: 2,000 kg/day
- **Total: 12,200 kg/day** (exceeds P3 daily production of 5,525 kg/day)

**P3 production is demand-constrained by supply, not by fleet demand.** Fleet demand exceeds P3 production capacity. This is a positive signal for project bankability — no offtake risk if fleet conversion rate is reasonable.

### 4.2 Fleet Conversion Ramp-Up

CNG conversion takes time — vehicles are converted incrementally as they come off lease or require maintenance. Realistic conversion schedule for revenue modelling:

| Year | Vehicles converted | Daily CNG demand | P3 daily production | Utilisation |
|---|---|---|---|---|
| 1 (COD) | 50 buses + 200 taxis | 4,200 kg | 5,525 kg | 76% |
| 2 | 80 buses + 500 taxis | 7,200 kg | 5,525 kg | 100% (capped by production) |
| 3 | Full ramp | 10,000+ kg | 5,525 kg | 100% |

From Year 2 onwards, production is the binding constraint (demand exceeds supply). P3 sells 100% of production.

---

*Document version 1.0 — March 2026*
