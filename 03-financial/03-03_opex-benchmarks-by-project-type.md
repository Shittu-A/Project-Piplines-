# 03-03 — OPEX Benchmarks by Project Type
*Last updated: March 2026 | Part of: 03-financial series*
*Depends on: 03-01*

---

## 1. Purpose

This document provides operating expenditure benchmarks for all 7 project types. These populate the OPEX tab of the financial model. All figures are in USD/year unless stated otherwise, at representative medium-scale project sizes.

Escalation: NGN-denominated opex items (staff, local maintenance, land lease) escalate at Nigerian CPI (base 18%/year). USD-denominated items (insurance, MRV, expatriate costs, key equipment maintenance) escalate at US CPI (base 2.5%/year). The financial model handles this through the MACRO tab.

---

## 2. Staffing Model

### 2.1 Headcount by Project Type (Indicative, Medium Scale)

| Role | P1 LFGE | P2 RNG | P3 Transport | P4 MSW-AD | P5 Food AD | P6 WWTP | P7 Closed LFG |
|---|---|---|---|---|---|---|---|
| Plant Manager | 1 | 1 | 1 | 1 | 1 | 0.5 (shared) | 0.5 |
| Senior Technician | 1 | 1 | 1 | 2 | 1 | 1 | 1 |
| Shift Technicians (×2 shifts) | 2 | 2 | 2 | 4 | 2 | 2 | 1 |
| Mechanical/Electrical Technician | 1 | 1 | 1 | 2 | 1 | 1 | 1 |
| Lab Technician (biogas/AD) | — | — | — | 1 | 1 | 0.5 | — |
| Weighbridge Operator | — | — | — | 1 | 1 | — | — |
| Driver / Logistics | 1 | 1 | 2 | 2 | 2 | — | 1 |
| Security (×3 shifts) | 3 | 2 | 2 | 3 | 2 | 1 | 2 |
| Admin / Finance | 1 | 1 | 1 | 1 | 1 | 0.5 | 0.5 |
| HSE Officer | 1 | 0.5 | 0.5 | 1 | 0.5 | 0.5 | 0.5 |
| **Total FTE** | **11** | **9.5** | **10.5** | **17** | **12.5** | **7** | **7.5** |

### 2.2 Salary Benchmarks (Nigeria, 2026)

| Grade | Annual Salary (NGN) | Annual Salary (USD at NGN 1,600) |
|---|---|---|
| Plant Manager | NGN 9,000,000–15,000,000 | USD 5,600–9,400 |
| Senior Technician | NGN 5,000,000–8,000,000 | USD 3,100–5,000 |
| Shift / Maintenance Technician | NGN 2,500,000–4,500,000 | USD 1,560–2,800 |
| Lab Technician | NGN 2,000,000–3,500,000 | USD 1,250–2,200 |
| Weighbridge / Logistics | NGN 1,500,000–2,500,000 | USD 940–1,560 |
| Security | NGN 900,000–1,500,000 | USD 560–940 |
| Admin / HSE | NGN 2,000,000–4,000,000 | USD 1,250–2,500 |

Staff costs are denominated in NGN and escalate at Nigerian CPI.

---

## 3. Maintenance Cost Benchmarks

### 3.1 Equipment Maintenance (% of Equipment CAPEX per year)

| Equipment Type | Annual Maintenance Rate | Notes |
|---|---|---|
| Gas engine (Jenbacher/Caterpillar) | 3.0–5.0% | High precision machinery; oil changes, injector replacements, major overhaul every 25,000–40,000 hours |
| Gas collection system (wells, piping) | 1.0–2.0% | Well workovers periodically; blower maintenance |
| Gas treatment equipment | 2.0–3.5% | H₂S media replacement; coalescing filters |
| Biomethane upgrading (PSA) | 2.5–4.0% | Adsorbent replacement every 3–7 years |
| AD tanks and mixing | 1.5–2.5% | Impeller and mixer maintenance; tank inspection |
| CHP engine (AD projects) | 3.0–5.0% | Same as gas engine |
| Electrical (switchgear, transformers) | 0.5–1.0% | Routine; major items replaced at end of life |
| Instrumentation and SCADA | 1.5–3.0% | Calibration, sensor replacement, software updates |

**Model input:** Blended maintenance rate of 3.5–4.5% of total mechanical and electrical CAPEX per year.

---

## 4. Consumables

| Consumable | Unit | Typical Cost (USD) | Notes |
|---|---|---|---|
| Engine lubricating oil | Per litre | USD 4–8/litre | Volume depends on engine size; ~0.3–0.5 g/kWh consumption |
| H₂S removal media (iron sponge or activated carbon) | Per tonne | USD 800–2,500/tonne | Replacement interval depends on H₂S concentration |
| Siloxane removal media (activated carbon) | Per tonne | USD 1,500–4,000/tonne | P1, P2, P3 only; less issue at AD plants |
| Inoculant for AD startup | Per tonne (wet weight) | USD 30–80/tonne | One-time startup cost; occasional top-up |
| Coagulant/flocculant for digestate dewatering | Per tonne | USD 200–400/tonne | P4, P5 only |
| Dewatering filter cloth/belts | Per set | USD 5,000–20,000/set | Replace every 12–24 months |
| Water | Per m³ | NGN 200–400/m³ | Site-specific; boreholes reduce cost |
| Antifreeze / coolant | Per litre | USD 3–6/litre | Engine cooling systems |

---

## 5. Insurance

| Insurance Type | Benchmark Premium |
|---|---|
| Construction All-Risk (CAR) | 0.8–1.5% of CAPEX (during construction) |
| Machinery / Equipment Breakdown | 0.3–0.7% of insured equipment value per year |
| Business Interruption (BI) | 0.5–1.0% of annual revenue per year |
| Third-Party Liability | USD 20,000–60,000 per year |
| Employers' Liability | USD 10,000–30,000 per year |
| Environmental Liability | USD 15,000–40,000 per year |
| **Total Insurance (operations phase)** | **~0.8–1.2% of total CAPEX per year** |

In Nigeria, insurance premiums may be higher than global benchmarks due to:
- Country risk loading
- Limited local insurance market depth for specialist equipment
- Reinsurance costs passed through

---

## 6. Carbon MRV Budget

| Item | Annual Cost (USD) |
|---|---|
| Gas flow metering — calibration | USD 3,000–8,000 |
| Gas analyser — maintenance and calibration | USD 5,000–12,000 |
| Monitoring data management system | USD 2,000–5,000 |
| Annual monitoring report preparation | USD 8,000–20,000 |
| Annual verification by DOE | USD 15,000–35,000 |
| Registry fees (Verra or GS) | USD 1,000–5,000 |
| DNA reporting and government liaison | USD 2,000–5,000 |
| **Total Annual MRV Budget** | **USD 36,000–90,000** |

Use USD 50,000/year as the base case MRV budget for medium-scale projects. This is a fixed cost regardless of credit volume — projects with higher credit volumes have better MRV economics per tCO₂e.

---

## 7. Management Fee

A management fee is charged by the project developer/manager to the SPV for project oversight, commercial management, and shareholder services. Benchmark: 3–5% of gross revenue per year. This appears as an opex line in the project model and is an intercompany payment to the developer entity.

---

## 8. Land Lease

| Project Type | Land Required | Annual Land Cost (Benchmark) |
|---|---|---|
| P1, P2, P3 at landfill | 0.5–2 ha within or adjacent to landfill | Embedded in GRSA royalty or USD 10,000–50,000/year |
| P4 MSW-AD (standalone) | 2–5 ha | NGN 5,000,000–20,000,000/year (USD 3,000–12,500) |
| P5 Food Waste AD | 1–3 ha | NGN 3,000,000–12,000,000/year (USD 1,900–7,500) |
| P6 WWTP Biogas | Footprint within WWTP | Embedded in hosting fee; USD 0–20,000/year |
| P7 Closed Landfill | Within landfill boundary | Embedded in GRSA royalty |

---

## 9. OPEX Summary by Project Type (Medium Scale, Year 1 Operations, USD/year)

| OPEX Line | P1 LFGE | P2 RNG | P3 Transport | P4 MSW-AD | P5 Food AD | P6 WWTP | P7 Closed LFG |
|---|---|---|---|---|---|---|---|
| Staff costs (USD equivalent) | 55,000 | 47,500 | 52,500 | 85,000 | 62,500 | 35,000 | 37,500 |
| Maintenance | 180,000 | 140,000 | 120,000 | 250,000 | 180,000 | 80,000 | 80,000 |
| Consumables | 45,000 | 35,000 | 30,000 | 60,000 | 45,000 | 15,000 | 20,000 |
| Insurance | 80,000 | 70,000 | 65,000 | 220,000 | 140,000 | 25,000 | 40,000 |
| Carbon MRV | 50,000 | 50,000 | 50,000 | 50,000 | 50,000 | 40,000 | 50,000 |
| Management fee (3% of revenue) | 45,000 | 60,000 | 40,000 | 90,000 | 65,000 | 15,000 | 25,000 |
| Land lease | 30,000 | 30,000 | 30,000 | 10,000 | 8,000 | 10,000 | 20,000 |
| Utilities and miscellaneous | 20,000 | 20,000 | 25,000 | 40,000 | 30,000 | 10,000 | 15,000 |
| **Total OPEX (Year 1, USD/year)** | **505,000** | **452,500** | **412,500** | **805,000** | **580,500** | **230,000** | **287,500** |
| **As % of total CAPEX** | ~5% | ~4.5% | ~5% | ~3.5% | ~3.5% | ~5% | ~7% |

*Note: Staff costs converted to USD at NGN 1,600/USD base rate; escalate NGN items at 18% CPI, USD items at 2.5% in model.*

---

*Document version 1.0 — March 2026*
