# 03-04 — Revenue Assumptions and Nigeria Pricing
*Last updated: March 2026 | Part of: 03-financial series*
*Depends on: 00-03, 00-04*

---

## 1. Purpose

This document defines the benchmark pricing assumptions for all revenue streams across the 7 projects, calibrated to Nigerian market conditions as of 2025–2026. These are the base-case input assumptions for the financial model REVENUE tab. Project-specific deviations (based on executed contracts or site-specific factors) are documented in the relevant `Px-06` financial model assumptions document.

All pricing is expressed in USD (reference currency) with NGN conversion notes. Financial models handle currency conversion through the MACRO tab FX assumptions.

---

## 2. Electricity Pricing — Industrial Captive PPA

### 2.1 Benchmark PPA Prices

The following prices reflect achievable rates in 2025–2026 for direct-wire or wheeled industrial captive PPAs in Nigeria:

| Consumer Type | Capacity Range | Base PPA Price | Basis |
|---|---|---|---|
| Multinational industrial (brewery, cement, FMCG) | 1–10 MW | USD 0.09–0.11/kWh | Diesel displacement at USD 0.20–0.25/kWh minus ~55% premium for renewable reliability |
| Large Nigerian corporate (Dangote, BUA, Flour Mills) | 1–10 MW | USD 0.09–0.12/kWh | Similar basis; slightly higher risk premium |
| Telecoms tower operators (IHS, ATC) | 100 kW–2 MW per site | USD 0.11–0.14/kWh | Very high diesel dependency; firm power premium |
| Data centres, cold chain | 500 kW–5 MW | USD 0.10–0.13/kWh | 24/7 uptime premium |
| Industrial estate (anchor + tenants) | 2–20 MW | USD 0.09–0.11/kWh | Blended rate across tenant mix |
| DISCO offtake (with credit enhancement) | Any | USD 0.06–0.08/kWh | MYTO-based; lower price; credit enhancement required |

**Model input (base case):** USD 0.10/kWh for industrial captive PPA

**Escalation:** 2.5% per year (USD CPI-linked)

**NGN equivalent (FY2026 at NGN 1,600/USD):** NGN 160/kWh

**Comparison benchmarks:**
- NERC MYTO grid tariff (industrial consumer): NGN 68–85/kWh (significantly below cost-reflective rate)
- Diesel generation cost to industrial user: NGN 320–480/kWh (at NGN 900–1,200/litre diesel)
- Gas generator cost (pipeline gas): NGN 80–120/kWh (where gas is available)
- Solar PV (off-grid, BESS-backed): NGN 150–200/kWh (comparable market for firm power)

The PPA price of NGN 160/kWh represents a 50–65% saving over diesel generation and a 20–50% premium over grid tariff — both commercially rational for the industrial offtaker.

---

## 3. Gas / Biomethane Pricing — Industrial Direct Supply

### 3.1 Benchmark Gas Prices

| Supply Basis | Price Range | Notes |
|---|---|---|
| NNPC regulated domestic gas | USD 2.50–4.50/MMBtu | Only for pipeline-connected large consumers |
| GACN spot market | USD 4.00–8.00/MMBtu | Growing market; variable |
| Biomethane (bilateral supply, P2 projects) | USD 5.00–7.50/MMBtu | Premium over pipeline gas; steep discount to diesel equivalent |
| Diesel thermal equivalent | USD 18–28/MMBtu | What industrial users pay if relying on diesel for heat |
| HFO thermal equivalent | USD 12–18/MMBtu | For boilers and industrial furnaces |
| LPG (cooking/small process heat) | USD 10–15/MMBtu | Retail LPG price |

**Model input (base case):** USD 6.00/MMBtu for biomethane (bilateral industrial supply)

**Escalation:** 2% per year (USD-linked)

**Conversion:** 1 MMBtu ≈ 26.4 Nm³ of methane at 100% purity; for 97% biomethane: 1 MMBtu ≈ 27.2 Nm³ of biomethane

At USD 6.00/MMBtu:
- Per Nm³ biomethane: ~USD 0.22/Nm³ (NGN 352/Nm³ at NGN 1,600/USD)

---

## 4. Transport Fuel Pricing — CBG

### 4.1 Benchmark CBG Prices

| Basis | Price | Notes |
|---|---|---|
| Compressed biomethane (CBG) — ex-plant | USD 0.55–0.75/kg | Delivered to fleet operator dispensing station |
| CNG (compressed natural gas) equivalent | USD 0.45–0.65/kg | Reference market price |
| Diesel (retail, 2026) | NGN 900–1,200/litre | ~USD 0.56–0.75/litre at NGN 1,600/USD |
| Diesel energy equivalent | ~1.35 kg CBG = 1 litre diesel (on energy basis) | |
| Fleet operator cost saving (CBG vs diesel) | 20–35% | Primary commercial driver |

**Model input (base case):** USD 0.65/kg CBG

**Escalation:** 3% per year (linked to Nigerian fuel price trajectory)

---

## 5. Gate Fees

### 5.1 Municipal Waste (P4 — MSW-AD)

Gate fees from municipalities for accepting organic MSW at the AD plant:

| Market Context | Gate Fee Range | Notes |
|---|---|---|
| Current landfill disposal cost to Lagos (LAWMA) | NGN 1,500–3,500/tonne | Internal cost only; often subsidised or unfunded |
| AD processing gate fee (competitive) | NGN 3,000–7,000/tonne | Must be competitive vs landfill cost to get contract |
| AD processing gate fee (target — P4) | NGN 4,000–6,000/tonne | Reflects genuine treatment cost + project return |
| Comparable markets (Ghana, Kenya) | USD 5–20/tonne | Nigeria is at the lower end due to low existing disposal costs |

**Model input (base case):** NGN 5,000/tonne (≈ USD 3.13/tonne at NGN 1,600/USD)

**Escalation:** Nigerian CPI (base 18% per year; real rate after USD conversion ≈ 5–8% real increase if NGN devalues in line with inflation differential)

**Note:** Gate fees are denominated in NGN and present FX risk. Model them in NGN with CPI escalation; convert to USD in the revenue calculation tab using the annual FX assumption.

### 5.2 Commercial and Food Waste (P5 — Food Waste AD)

Commercial waste generators pay higher gate fees due to:
- Regulatory pressure to divert from landfill
- ESG obligations (multinationals with zero-waste-to-landfill commitments)
- Convenience value of off-site disposal

| Waste Type | Gate Fee Range (NGN/tonne) | Notes |
|---|---|---|
| Supermarket food waste | NGN 6,000–12,000/tonne | Multinationals (Shoprite, Spar) willing to pay premium |
| Catering and hospitality waste | NGN 5,000–10,000/tonne | Hotels, fast food chains |
| Food manufacturer organic waste | NGN 4,000–9,000/tonne | Depends on waste type and volume |
| Brewery spent grain | NGN 2,000–5,000/tonne | Lower fee; high volume; consistent quality |
| Slaughterhouse waste | NGN 5,000–15,000/tonne | High biogas yield; operators motivated to reduce odour complaints |
| Market waste (raw) | NGN 2,000–4,000/tonne | Lower quality; mixed organic; lower gate fee |

**Model input (base case):** NGN 7,000/tonne blended (≈ USD 4.38/tonne)

---

## 6. Carbon Credit Revenue

### 6.1 Benchmark Pricing by Standard

| Standard | Methodology | Base Price | Downside | Upside |
|---|---|---|---|---|
| Verra VCS (VCU) | ACM0001 (landfill gas) | USD 12/tCO₂e | USD 7 | USD 20 |
| Verra VCS (VCU) | AMS-III.G (LFG small-scale) | USD 11/tCO₂e | USD 6 | USD 18 |
| Verra VCS (VCU) | AMS-III.H (WWTP) | USD 10/tCO₂e | USD 6 | USD 16 |
| Verra VCS (VCU) | AMS-III.D (AD organic waste) | USD 11/tCO₂e | USD 7 | USD 18 |
| Gold Standard (GS-VER) | Landfill Gas / Biogas | USD 18/tCO₂e | USD 10 | USD 28 |
| Gold Standard (GS-VER) | Biogas + SDG premium | USD 20/tCO₂e | USD 12 | USD 30 |

**Forward sale discount:** 15–25% below spot for 5–10 year forward agreements
- Forward VCS base price: USD 9–10/tCO₂e
- Forward GS base price: USD 14–15/tCO₂e

**DFI DSCR haircut applied in model:** 50% of contracted carbon revenue credited to DSCR; uncontracted carbon revenue excluded from DSCR calculation.

### 6.2 Carbon Revenue Modelling by Project

| Project | Standard | Annual Credits | Base Price | Annual Carbon Revenue (USD) | DFI DSCR-credited Revenue |
|---|---|---|---|---|---|
| P1 — LFGE (5 MW) | VCS | 25,000 tCO₂e | USD 12 | USD 300,000 | USD 150,000 |
| P2 — LFG to RNG | VCS | 35,000 tCO₂e | USD 12 | USD 420,000 | USD 210,000 |
| P3 — LFG Transport | VCS | 20,000 tCO₂e | USD 11 | USD 220,000 | USD 110,000 |
| P4 — MSW-AD | GS | 15,000 tCO₂e | USD 18 | USD 270,000 | USD 135,000 |
| P5 — Food Waste AD | GS | 10,000 tCO₂e | USD 18 | USD 180,000 | USD 90,000 |
| P6 — WWTP Biogas | VCS | 8,000 tCO₂e | USD 10 | USD 80,000 | USD 40,000 |
| P7 — Closed Landfill | VCS | 20,000 tCO₂e | USD 12 | USD 240,000 | USD 120,000 (contracted FW) |

Note: P7 carbon revenue treated differently — contracted forward sale treated as primary revenue; all USD credited to DSCR (not just 50%) if forward sale agreement with creditworthy buyer is in place.

---

## 7. Digestate / Biofertiliser Revenue

For P4 (MSW-AD) and P5 (Food Waste AD), digestate production represents an additional revenue stream:

| Product | Price Benchmark | Volume | Annual Revenue Estimate |
|---|---|---|---|
| Liquid digestate (biofertiliser) | NGN 3,000–8,000/tonne | Variable; ~20% of input waste volume | NGN 30–80M/year for 50,000 t/yr plant |
| Dried/pelletised digestate | NGN 10,000–25,000/tonne | Lower volume (dewatering required) | Higher per tonne but higher processing cost |

**Constraints:** Nigeria's agriculture market is dominated by government-subsidised inorganic fertiliser. Biofertiliser adoption requires market development and education. Near-term buyers: commercial farms, horticulture, agribusiness companies (Olam, Cargill, Flour Mills farms). Revenue should be modelled conservatively (50% of potential) until market development is demonstrated.

**Model input (base case):** NGN 5,000/tonne liquid digestate; 30% of total digestate volume sold; balance disposed at cost.

---

## 8. Heat Revenue (CHP Projects)

Where heat from CHP gas engines is supplied to an adjacent industrial user:

| Buyer Type | Indicative Heat Price | Notes |
|---|---|---|
| Adjacent brewery (steam) | NGN 15–25/kWh thermal | Based on LPG equivalent cost saving |
| Food processor (low-grade heat) | NGN 10–18/kWh thermal | Based on diesel boiler equivalent |
| On-site digester heating (P4, P5, P6) | Not sold — cost saving | Reduces gas consumption for digester heating; modelled as opex saving |

**Model input:** Include heat revenue only where a specific heat offtaker is identified and contracted. Do not include speculative heat revenue in base case.

---

## 9. Nigeria Macro Assumptions Summary

| Parameter | Base Case | Downside | Source/Basis |
|---|---|---|---|
| NGN/USD (base, FY2026) | 1,600 | 1,600 | CBN official rate estimate |
| Annual NGN devaluation | 12% | 20% | Structural pressure; import dependency |
| Nigerian CPI (annual) | 18% | 25% | Current trajectory; NBS data |
| US CPI (annual) | 2.5% | 3.5% | US Federal Reserve target range |
| SOFR (base rate) | 4.50% | 5.50% | Fed Funds path |
| DFI margin over SOFR | 3.00–4.00% | 4.00–5.00% | DFI lending benchmarks |
| Diesel price (NGN/litre) | 1,000 | 1,300 | Subsidy removal assumption |
| Nigerian gas price (regulated, USD/MMBtu) | 3.50 | 3.00 | Domestic gas supply obligation pricing |

---

*Document version 1.0 — March 2026*
*Next document: 04-01_carbon-market-strategy.md*
