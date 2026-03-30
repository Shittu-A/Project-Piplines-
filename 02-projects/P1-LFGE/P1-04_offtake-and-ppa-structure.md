# P1-04 — Offtake and PPA Structure: LFGE
*Last updated: March 2026 | Part of: 02-projects/P1-LFGE*

---

## 1. Offtake Strategy Overview

The **industrial captive Power Purchase Agreement (PPA)** is the bankable offtake structure for all P1 LFGE projects in Nigeria. DISCO (distribution company) offtake is not bankable as a primary revenue source without DFI-grade credit enhancement — the DISCO creditworthiness problem (see 00-03) makes DISCO PPAs insufficient for DSCR ≥ 1.3x.

**Bankable offtake hierarchy:**

| Rank | Structure | Bankability |
|---|---|---|
| 1 | Industrial captive PPA — multinational parent guarantee | Highest |
| 2 | Industrial captive PPA — Nigerian listed company; strong balance sheet | Bankable |
| 3 | Industrial captive PPA — strong Nigeria private company; L/C backing | Bankable with LC/guarantee |
| 4 | DISCO PPA + GuarantCo PRG + escrow | Bankable (complex; higher cost) |
| 5 | NBET bulk power PPA | Not bankable (NBET creditworthiness) |

---

## 2. Target Offtaker Sectors and Creditworthiness Assessment

### 2.1 Breweries (Primary Target)

**Why breweries are the best P1 offtakers:**
- 24/7 process operation → 8,000+ hours/year demand (matches 92% availability target)
- Power is 15–25% of operating cost → strong motivation for reliable, cost-competitive supply
- Multinational parent (Dutch, British, Belgian) provides parent company guarantee → DFI-bankable
- Manufacturing facilities near or within 10 km of priority landfill sites

**Key targets:**

| Company | Plant location | Power demand | Parent guarantee | Distance to site |
|---|---|---|---|---|
| Nigerian Breweries (Heineken) | Ibadan (largest plant) | 8–12 MW | Heineken NV (Amsterdam) | 8 km from Ajakanga |
| Nigerian Breweries | Lagos (Aba Road) | 6–9 MW | Heineken NV | 15 km from Olusosun |
| Guinness Nigeria (Diageo) | Ogba, Lagos | 5–8 MW | Diageo plc (London) | 12 km from Olusosun |
| International Breweries (ABInBev) | Sagamu, Ogun | 4–7 MW | AB InBev (Belgium) | 35 km from Olusosun |

**Engagement approach:** Approach HSE/Sustainability Director first (ESG angle — reduce Scope 2 emissions); then CFO (cost reduction angle). Heineken NV has published 2030 renewable electricity targets — Nigerian Breweries plants must contribute.

### 2.2 Cement Companies

| Company | Plant | Power demand | Creditworthiness |
|---|---|---|---|
| Dangote Cement (BUA Group) | Ibese, Ogun State | 40–80 MW | Strong; NSE listed |
| Lafarge Africa (Holcim) | Ewekoro, Ogun State | 30–60 MW | Holcim parent guarantee |
| Dangote Cement | Obajana, Kogi | 80–120 MW | NSE listed |

Note: Cement plants are too large for a 5 MW LFGE project to fully supply. However, LFGE can supply 5–15% of cement plant demand as a supplementary source alongside other captive generation. Cement companies are good PPAs as supplementary off-takers within a larger captive power arrangement.

### 2.3 Telecoms Tower Clusters (IHS Towers, ATC Nigeria)

**Structure:** Aggregate demand from 50–200 towers in a geographic cluster; supply from a single LFGE plant via point-to-point grid connection.

| Company | Towers in Lagos | Aggregated demand | Notes |
|---|---|---|---|
| IHS Towers | ~3,500 towers Lagos metro | ~35–70 MW aggregate | USD billing; ESG mandated |
| ATC Nigeria | ~2,000 towers Lagos | ~20–40 MW aggregate | American Tower; USD billing |

For a 5 MW project, target 70–100 towers within 5 km of delivery point. IHS Towers has signed renewable energy PPAs in other African markets — approach IHS Nigeria Sustainability/Energy team.

**Challenge:** Tower-to-tower power delivery requires distribution network; cannot use direct wire to all towers. Workaround: Deliver to DISCO point of injection and use DISCO network with curtailed off-take; or use P2P fiber-optic and meter ring with NERC eligible customer framework.

### 2.4 Data Centres

| Facility | Location | Power demand | Notes |
|---|---|---|---|
| Rack Centre (MainOne/Equinix) | Lekki Phase 1, Lagos | 5–10 MW | Equinix parent; Tier III facility |
| MDXi (MainOne) | Kano, Lagos, Abuja | 2–5 MW each | Rapidly expanding |
| Medallion Data Centre | Victoria Island, Lagos | 3–6 MW | Nigerian private |

Data centres require 99.99%+ reliability — LFGE must be sold as supplementary source, not sole supply. Data centres are good secondary offtakers (ESG narrative; premium pricing) but rarely the primary bankable offtaker.

### 2.5 Federal Government Ministries, Departments, and Agencies (MDAs) — Abuja Site

For Gosa/Mpape Abuja, federal government MDAs and diplomatic missions are viable offtakers:
- Ministry complexes: National Hospital Abuja, NNPC Towers, Ministries complex (Shehu Shagari Way) — 2–8 MW each
- Diplomatic missions: US Embassy, EU Delegation, British High Commission — 0.5–2 MW each
- Power delivery: Direct buried cable within FCT to public institution complexes

**Creditworthiness:** Federal MDAs have poor payment records historically. Structure: Central Bank of Nigeria escrow or Federal Government Treasury Single Account (TSA) automatic deduction for power payment. NERC has issued guidelines for government-to-generator PPAs.

---

## 3. PPA Structure: Key Terms

### 3.1 Pricing Mechanism

**Recommended structure: Two-part tariff (capacity charge + energy charge)**

**Capacity charge:**
- USD per kW-month of contracted capacity
- Payable whether or not energy is dispatched (subject to availability)
- Covers fixed costs: debt service, O&M fixed, insurance
- Firm capacity = N-1 installed capacity (e.g. 4,275 kW with 4 × J420 at N-1)
- Rate: USD 8–12/kW-month (USD 96–144/kW-year)

**Energy charge:**
- USD per kWh generated and delivered
- Covers variable costs: O&M variable, gas treatment consumables
- Rate: USD 0.05–0.07/kWh (variable component above capacity charge)

**Blended effective rate (reference 5 MW project):**
```
Capacity charge: 4,275 kW × USD 10/kW-month × 12 = USD 513,000/year
Energy charge: 38,421,600 kWh × USD 0.085 = USD 3,265,836/year
Total revenue: USD 3,778,836/year
Effective rate: USD 3,778,836 / 38,421,600 kWh = USD 0.098/kWh
```

Blended effective rate falls within the target USD 0.09–0.11/kWh range.

**Alternative (simpler structure acceptable to some offtakers): Single all-in energy rate**
- USD 0.10/kWh; take-or-pay on 85% of annual contracted generation
- Simpler to model and explain to offtaker
- Less precise revenue predictability for debt service → lenders prefer two-part tariff

### 3.2 Currency and Indexation

**USD-indexed pricing is non-negotiable for bankability.** The LFGE project's capital costs, debt service, and equipment costs are primarily in USD. A naira-denominated PPA exposes the project to FX devaluation.

**Acceptable currency structures:**

| Structure | Description | Lender acceptance |
|---|---|---|
| USD-indexed NGN billing | Invoice in USD; pay in NGN at CBN official rate | Accepted |
| Pure USD billing (ECA/eligible customer) | Invoice and pay in USD | Accepted (requires NERC eligible customer status or DFI waiver) |
| NGN fixed rate | NGN fixed; no indexation | Not bankable — fails FX stress test |
| NGN + annual CPI escalator | Some protection but insufficient | Marginal; lender haircut required |

**Escalation:** USD-indexed PPA with annual CPI escalation capped at 2.5% (USD CPI) on energy component. Capacity charge: fixed in real terms (no escalation).

### 3.3 Take-or-Pay and Availability Provisions

**Minimum take-or-pay:** 80–85% of annual contracted generation (AEG)

```
AEG = Firm capacity (kW) × 8,760 hours × Contracted availability (92%)
AEG = 4,275 kW × 8,760 × 0.92 = 34,434,840 kWh/year
Minimum take-or-pay: 34,434,840 × 0.85 = 29,269,614 kWh/year
```

If offtaker takes less than minimum, they still pay for the shortfall (take-or-pay payment).

**Developer availability warranty:** Developer guarantees 92% average annual availability (calculated quarterly). If availability falls below 85% in any quarter, capacity charge is reduced pro-rata for that quarter. Below 75%: performance LD applies.

**Force majeure:** Standard majeure list (extended to cover "civil unrest materially affecting site access" — Lagos-specific addition).

### 3.4 Term and Renewal

- **Initial term:** 15 years from COD
- **Renewal:** Offtaker has option to renew for 5 years on same terms (adjusted by CPI)
- **Termination for convenience (offtaker):** 18-month notice + termination payment equal to outstanding debt + 12 months revenue
- **Termination for default (developer):** 6-month cure period for most defaults before offtaker termination right

### 3.5 Direct Agreement with Lenders

DFI lenders require a **direct agreement** between themselves and the offtaker. This agreement:
- Allows lenders to step in and operate the project if the developer defaults
- Provides lenders with right to cure developer defaults before offtaker can terminate
- Requires offtaker to notify lenders of any developer breach
- Establishes lender consent rights for PPA amendment

Securing the direct agreement is a key closing condition. Negotiate upfront — do not leave for financial close.

---

## 4. NERC Eligible Customer Framework

For industrial captive PPAs, the developer must ensure the offtaker qualifies as a NERC "eligible customer" (or obtain a NERC self-generation licence).

**NERC eligible customer:** Any consumer with average monthly consumption > 2 MWh or maximum demand > 1 MVA may negotiate direct supply from a licensed generator (EPSRA 2005, Section 26).

All brewery, cement, telecoms, and data centre offtakers qualify comfortably under this threshold.

**Developer licences required:**
- Generation licence (≥ 1 MW or supplying third party): Apply to NERC immediately after PPA term sheet
- System operating permit (if using DISCO distribution network for delivery): Apply to DISCO + NERC
- Captive PPA registration: File PPA with NERC within 30 days of execution

**Direct wire (preferred for bankability):**
- Developer lays its own 11kV cable from generator to offtaker intake substation
- Bypasses DISCO network entirely
- Eliminates DISCO billing/collection risk
- Requires NERC approval of direct wire route + wayleave from Lagos State (or FCT)

**Wheeled supply (via DISCO network):**
- Generator injects power at DISCO network; offtaker credited at delivery point
- Wheeling charge: NGN 8–15/kWh (DISCO transit charge; reduces project margin)
- DISCO credit risk reintroduced for wheeling charge collection
- Acceptable if direct wire is impractical (long distance > 15 km)

---

## 5. PPA Development Process

### 5.1 Timeline

| Stage | Activity | Timeline |
|---|---|---|
| Offtaker identification | Map target offtakers within 10 km of landfill site | Month 1–3 |
| Initial NDA + meeting | Approach HSE/Sustainability + CFO; introduce project | Month 2–4 |
| Non-binding LOI | Letter of Intent — confirms interest; sets headline terms | Month 4–8 |
| Term sheet | Detailed commercial term sheet (non-binding) | Month 8–14 |
| PPA draft | First draft PPA circulated (developer-led) | Month 12–18 |
| Negotiation | 3–5 rounds of negotiation; DFI counsel reviews | Month 15–22 |
| Execution | PPA signed; direct agreement simultaneously | Month 20–26 |
| Financial close CP | PPA is a condition precedent to financial close | Month 24–30 |

The PPA must be **executed** (not just term-sheeted) before most DFI lenders will commit to financial close. Start offtaker engagement as early as possible — often the critical path for project development.

### 5.2 Offtaker Due Diligence

Before executing PPA, obtain and review:
- Most recent 3 years audited financial statements
- Credit rating (if publicly rated — Nigerian Breweries is NSE-listed; Heineken/Diageo are investment grade)
- Corporate authorisation resolution for PPA execution
- Confirmation of power demand profile (past 24 months DISCO billing records)
- Parent company guarantee confirmation (for multinationals — obtain parent board approval)

### 5.3 Common PPA Negotiation Issues

| Issue | Offtaker position | Bankable resolution |
|---|---|---|
| USD indexation | "We want NGN billing" | NGN billing at CBN official rate acceptable; USD indexation mechanism in PPA |
| Take-or-pay level | "We won't commit to 85%" | 75% minimum with capacity charge mechanism to maintain revenue floor |
| Direct wire cost | "We won't pay for cable installation" | Capitalise cable cost into CAPEX; amortise through capacity charge |
| Term length | "10 years maximum" | 12-year minimum for bankability; 15 preferred — offer step-down pricing after Year 12 as incentive |
| Parent guarantee | "Our Nigerian subsidiary is the party" | IFC will not accept Nigerian subsidiary alone for >USD 5M obligation; parent guarantee required |

---

## 6. Carbon Integration with PPA

The PPA electricity offtaker may also wish to claim Scope 2 renewable electricity benefits. Structure:

**Option A — Bundled REC approach:**
- PPA includes electricity + renewable attribute certificate (similar to IREC concept)
- Developer transfers all renewable attributes with electricity delivery
- Simpler for offtaker's ESG reporting
- Developer retains VCS carbon credits (separate from electricity renewable attributes)

**Option B — Unbundled:**
- Developer sells electricity only under PPA
- Developer sells VCS/GS carbon credits separately to corporate buyers on the voluntary market
- Offtaker cannot claim direct renewable supply benefit for Scope 2 reporting without separate IREC purchase

**Recommendation:** Option B — maximise carbon credit revenue by selling separately to premium corporate buyers. VCS Article 6 credits command higher prices than bundled RECs in most markets.

---

*Document version 1.0 — March 2026*
