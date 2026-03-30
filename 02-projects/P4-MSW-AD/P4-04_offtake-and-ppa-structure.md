# P4-04 — Offtake and PPA Structure: MSW-AD
*Last updated: March 2026 | Part of: 02-projects/P4-MSW-AD*

---

## 1. Revenue Streams and Offtake Contracts Required

MSW-AD has a more complex offtake structure than P1 LFGE because it has multiple revenue streams requiring separate contractual arrangements:

| Revenue stream | Contract type | Counterparty type |
|---|---|---|
| Electricity | Power Purchase Agreement (PPA) | Industrial captive user |
| Waste reception | Waste Supply and Gate Fee Agreement (WSGFA) | Waste authority (LAWMA/OSWMA) + commercial generators |
| Carbon credits | Emission Reduction Purchase Agreement (ERPA) | Carbon buyer |
| Digestate/compost | Digestate/Compost Offtake Agreement | Farmers / fertiliser distributors |
| CHP heat (optional) | Heat Supply Agreement | Adjacent industrial heat user |

All five revenue streams must be structured, and the top two (PPA + WSGFA) must be executed before financial close.

---

## 2. Waste Supply and Gate Fee Agreement (WSGFA)

### 2.1 Gate Fee as a Revenue Stream

Unlike P1 (LFGE), where gas rights are granted as an in-kind consideration by LAWMA, MSW-AD receives a **gate fee** — a cash payment per tonne of waste accepted. This is because the AD facility provides a waste management service: diverting waste from landfill and treating it.

Gate fee is the primary security revenue for lenders because:
- It is partially independent of energy output (gate fee paid on waste delivered regardless of plant operation)
- It provides revenue even during engine downtime
- It compensates for variable biogas yield

### 2.2 WSGFA Key Terms

**Counterparty options:**

| Counterparty | Gate fee rate | Creditworthiness | Enforcement |
|---|---|---|---|
| LAWMA (municipal waste) | NGN 4,000–7,000/t | Poor — state authority; payment delays common | Escrow mechanism required |
| OSWMA (Ogun State, for Agbara) | NGN 4,000–6,000/t | Medium — FCT-adjacent; better than LAWMA | Irrevocable standing order |
| Commercial food establishments | NGN 8,000–15,000/t | Variable; better large operators | Direct contract |
| Industrial generators (brewery, food processor) | NGN 12,000–20,000/t | Good (multinational) | Standard commercial contract |

**Minimum tonnage guarantee:**
- Authority commits to deliver minimum 80% of design capacity (400 t/day for 500 t/day plant)
- If delivery falls below minimum: deficiency payment = gate fee × (minimum − delivered tonnes)
- Deficiency mechanism is the critical lender protection for gate fee revenue

**Waste specification:**
- Minimum OFMSW content: 55% of total delivered waste
- Moisture limit: Minimum 30% moisture (to ensure slurrification; extremely dry waste reduces biogas yield)
- Prohibited materials: Hazardous waste, clinical waste, electronics, bulky items > 1m
- Inspection right: Developer may reject non-conforming loads; rejected loads returned at authority's cost

**Gate fee payment:**
- Monthly invoicing; payment within 30 days
- For LAWMA/OSWMA: Payment via LASG Irrevocable Standing Payment Order (ISPO) from Lagos State Revenue account — same mechanism used for DISCO tariff collection
- For commercial customers: Direct debit or bank transfer

**Currency:**
- Municipal waste gate fee: NGN-denominated (LAWMA/OSWMA cannot pay USD)
- Industrial waste gate fee: USD-indexed (NGN at CBN official rate) — negotiable with multinationals
- Escalation: NGN gate fee: annual CPI escalation (max 15%); USD gate fee: USD CPI (max 2.5%)

**WSGFA term:** 20 years (minimum); renewable. Lenders require term at least equal to debt tenor + 3 years.

### 2.3 Gate Fee Revenue Risk

The NGN gate fee creates a currency mismatch — debt service is USD (DFI loan), but a significant portion of revenue is NGN. Structure to mitigate:

1. **Diversify to USD gate fee sources:** Pursue industrial waste contracts (breweries, food processors) where USD-indexed billing is achievable. Target 25–30% of tonnage from USD-indexed sources.

2. **PPA USD indexation covers debt service:** Structure financial model so PPA electricity revenue (USD-indexed) covers ≥ 100% of debt service independently. Gate fee is then additional cash for OPEX and equity.

3. **Natural hedge:** NGN-denominated OPEX (local staff, land lease, compost marketing) is paid from NGN gate fee revenue. USD-denominated OPEX (Clarke Energy O&M, imported consumables) paid from PPA USD revenue.

---

## 3. PPA Structure

### 3.1 Offtaker Target — Agbara Industrial Estate

For the Agbara reference site, target offtakers within the industrial estate:

| Company | Plant | Power demand | Distance | PPA attractiveness |
|---|---|---|---|---|
| Nestlé Nigeria | Agbara plant (largest in Nigeria) | 12–18 MW | 3–5 km | Multinational; ESG commitment; process heat potential (CHP) |
| Procter & Gamble Nigeria | Agbara plant | 5–9 MW | 3–5 km | Multinational; USD billing capacity |
| Unilever Nigeria | Agbara plant | 4–8 MW | 3–5 km | Multinational; Unilever Zero Carbon Factories commitment |
| Agbara Estates Ltd (industrial estate mgmt) | Communal supply | Up to 20 MW aggregate | On-site | Single counterparty for multiple tenants |

**Recommended primary target:** Nestlé Nigeria or Agbara Estates Ltd.

Nestlé has published science-based targets requiring 100% renewable electricity by 2030 across African manufacturing facilities. A direct captive PPA with Agbara Estates Ltd potentially provides stable demand aggregated across all tenants (Nestlé, P&G, Unilever, and others).

### 3.2 PPA Commercial Terms

| Term | Specification |
|---|---|
| Contract capacity | 3,500 kW (N-1 basis: 2 of 3 engines running) |
| Take-or-pay | 80% of annual contracted generation |
| Capacity charge | USD 9–11/kW-month |
| Energy charge | USD 0.09–0.11/kWh |
| Effective blended rate | USD 0.09–0.11/kWh |
| Currency | USD-indexed; NGN billing at CBN rate |
| Term | 15 years from COD |
| Annual energy escalation | USD CPI capped at 2.5%/year |
| Direct wire | 11kV cable from generator to Agbara industrial estate intake substation |

### 3.3 Gate Fee vs. PPA Revenue Balance

**Financial model base case (500 t/day input; 3.5 MW):**

```
PPA revenue (USD): 24,900 MWh × USD 0.10/kWh = USD 2,490,000/year
Gate fee revenue (NGN): 500 t/day × 365 × NGN 6,000 = NGN 1,095,000,000/year
Gate fee in USD at NGN 1,600/USD: USD 684,375/year
Total electricity + gate fee: USD 3,174,375/year
```

Gate fee represents 22% of total combined electricity + gate fee revenue in USD terms. As NGN depreciates, gate fee USD-equivalent declines — this is a structural FX risk managed by the USD-indexed PPA covering debt service.

**DSCR test (electricity + gate fee + contracted carbon only):**
- Debt service (Year 3): ~USD 1,450,000/year (see P4-06)
- Revenue for DSCR: USD 3,174,375 + USD 125,000 (50% haircut contracted carbon) = USD 3,299,375
- EBITDA margin: USD 3,299,375 − USD 1,100,000 OPEX = USD 2,199,375 CFADS
- DSCR: USD 2,199,375 / USD 1,450,000 = **1.52x** — acceptable

---

## 4. Digestate and Compost Offtake

### 4.1 Market Assessment

**Nigerian compost market:**
- Urban agriculture is significant in Lagos peri-urban belt (Ogun State, Ondo boundary)
- Smallholder farmers: 1–5 hectare plots growing vegetables, fruit for Lagos market
- Current soil amendment: Chemical fertiliser (Dangote/OCP) at NGN 25,000–40,000 per 50 kg bag
- Compost from MSW-AD: Competitive at NGN 3,000–6,000/tonne (compared to chemical equivalent)
- Demand: Estimated 50,000–100,000 tonnes/year compost demand within 50 km of Agbara

**Digestate offtake structure:**
- Compost distributor agreement: Annual contract with agricultural input dealer or farmer cooperative
- Quantity: ~20,000 tonnes/year at commissioning; growing with market development
- Price: NGN 4,000/tonne (conservative); delivered to farm gate by project truck
- Annual revenue: ~USD 45,000 at NGN 1,600/USD (supplementary; not counted for DSCR)

**Risk:** Compost quality failure (heavy metals). If compost must be landfilled instead:
- Compost revenue = zero
- Landfill disposal cost = NGN 2,000–3,000/tonne = additional OPEX USD ~34,000/year
- Model compost as USD 0 in conservative DSCR case; show as upside

### 4.2 Liquid Digestate — Land Application

- 400 t/day liquid fraction = 146,000 m³/year
- Cannot be cost-effectively transported far — land application within 10 km radius
- Land application agreements with periurban farmers (free; farmer benefits from nutrient value)
- Require LASEPA land application permit (NASC nutrient rate calculations)

---

## 5. Carbon Offtake (ERPA)

### 5.1 Applicable Carbon Methodologies for MSW-AD

| Methodology | Standard | What it credits | Annual volume estimate |
|---|---|---|---|
| AMS-III.D | VCS | Biogas generation from organic waste (methane recovery) | ~15,000 tCO₂e |
| ACM0022 | VCS | Avoided landfill methane (waste diversion) | ~20,000 tCO₂e |
| GS MSW-AD | Gold Standard | Combined: methane recovery + grid displacement | ~40,000 tCO₂e (with SDG premium) |

**Recommendation:** Register under VCS ACM0022 (waste diversion primary) + AMS-III.D (biogas utilisation secondary) via dual methodology approach, or use Gold Standard for single registration with community SDG narrative.

GS is recommended at Agbara because:
- Nestlé offtaker has GS preference for corporate carbon claims
- Community benefits (employment, waste management improvement, composting for smallholders) are strong SDG demonstration
- GS premium pricing: USD 18–25/tCO₂e vs. USD 10–15/tCO₂e for VCS ACM0022

### 5.2 ERPA Terms

Same structure as P1-LFGE:
- Tranche A (40% of credits): Fixed-price ERPA with creditworthy buyer; DFI-bankable
- Tranche B (30%): Price floor + upside participation
- Tranche C (30%): Spot market
- GS preferred buyer: European corporate sustainability/procurement team
- Target buyers: Nestlé itself (as offtaker), Unilever, ABInBev sustainability teams

---

## 6. Contract Sequencing and Development Critical Path

For MSW-AD, the WSGFA and PPA are co-critical path items. Both must be executed before financial close.

**Recommended sequencing:**

```
Month 1–3:   LAWMA/OSWMA engagement; Nestlé/Agbara Estates initial meeting
Month 3–6:   BMP testing (independent); waste composition survey
Month 6–12:  WSGFA term sheet; PPA LOI; ESIA baseline begins
Month 12–18: WSGFA draft + negotiation; PPA term sheet agreed
Month 18–24: WSGFA executed (LAWMA Board approval required)
Month 20–26: PPA executed + direct agreement
Month 24–30: Financial close
```

**Key risk:** WSGFA negotiation with LAWMA is frequently the slowest step — LAWMA Board approval requires Commissioner-level champion and can be delayed by political change. Mitigation: Secure commercial industrial waste supply agreements (breweries, food processors) as partial back-up to reduce LAWMA dependency below 60% of total supply.

---

*Document version 1.0 — March 2026*
