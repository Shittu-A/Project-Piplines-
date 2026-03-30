# P2-04 — Offtake and Gas Supply Agreement: LFG to RNG
*Last updated: March 2026 | Part of: 02-projects/P2-LFG-RNG*

---

## 1. Offtake Structure Overview

P2 monetises LFG as a commodity (gas) rather than electricity. The offtake structure is a **Gas Supply Agreement (GSA)** — analogous to a PPA for electricity projects but with gas-specific mechanics. The GSA must be bankable:
- Creditworthy buyer (DFI-accepted counterparty)
- Take-or-pay or capacity reservation mechanism (minimum volume guarantee)
- USD pricing (or USD-indexed) with floor price
- 10–15 year term matching debt tenor
- Lender direct agreement and step-in rights

---

## 2. Target Offtake Markets and Buyers

### 2.1 Industrial Gas Consumers (Ikeja Industrial Estate)

The Ikeja Industrial Estate in Lagos (within 4 km of Olusosun via private pipeline) hosts:
- Nigerian Breweries (Heineken) Iganmu and Ota plants: Process heat and steam generation; natural gas dependency
- Guinness Nigeria (Diageo) Ogba Brewery: Significant gas demand; currently uses diesel + LPG
- Seven-Up Bottling (PepsiCo franchise): Ibadan and Lagos plants
- Nestle Nigeria (Flowergate factory, Ogun State — 50 km; pipeline not viable)
- IHS Towers: Generator fuel — LPG/diesel; CNG substitute possible

**Target: Nigerian Breweries Iganmu / Ota plants**
- Combined natural gas demand: ~15 MMNm³/year (process heat + steam)
- Current supply: Mainly LPG at NGN 800–1,000/kg; some grid gas where available
- P2 could displace 6.1 MMNm³/year (40% of NB demand at Olusosun reference scale)
- Value proposition: RNG at USD 0.33/Nm³ vs. LPG equivalent cost USD 0.55–0.65/Nm³ (gas thermal equivalent basis)
- Heineken sustainability reporting: RNG qualifies as renewable energy in Heineken NV Scope 2 (if natural gas internally consumed for energy)

### 2.2 LAMATA CNG for BRT Fleet

Lagos Metropolitan Area Transport Authority (LAMATA) operates:
- ~600 articulated CNG buses (Zhongtong, Scania, and Volvo CNG variants)
- Current CNG supply: Petrolex and MRS CNG stations on BRT corridors
- Berger terminal CNG dispensing depot: 4 km from Olusosun (via Airport Road)
- Daily CNG consumption (600 buses × 60 Nm³/bus/day): ~36,000 Nm³/day = 13.1 MMNm³/year

**P2 supply to LAMATA:**
- P2 produces 6.1 MMNm³/year (47% of LAMATA daily CNG demand)
- CNG supply by tube trailer: P2 compresses to 200 bar; trailers transport to Berger depot
- LAMATA offtake price: USD 0.35/Nm³ (CNG ex-depot; includes delivery allowance)
- Creditworthiness: LAMATA is Lagos State government entity — requires LASG guarantee; Lagos State has strong creditworthiness (A- rated by GCR for bond issuance)
- DFI treatment: Lagos State guarantee qualifies if LASG is direct guarantor of LAMATA offtake obligation

### 2.3 Industrial LPG Substitution Programme

**Emerging market:** Lagos commercial kitchens (hotels, restaurants, canteens) and industrial bakeries currently use LPG cylinders. Pipeline CNG or biomethane can substitute at lower cost.

| Buyer segment | Daily demand (Nm³) | Addressable by P2 | Price range |
|---|---|---|---|
| Hotels and large restaurants (50 outlets) | 5,000–8,000 | Yes (tube trailer) | USD 0.40–0.50/Nm³ |
| Industrial bakeries (20 facilities) | 3,000–5,000 | Yes | USD 0.38–0.45/Nm³ |
| Food processing factories (10 facilities) | 8,000–15,000 | Yes (pipeline or trailer) | USD 0.32–0.40/Nm³ |

**This market is fragmented** — requires gas distribution company as intermediary (e.g., Gaslink Nigeria, IGL, local CNG distribution company).

**Recommended approach:** Sign umbrella gas supply agreement with a CNG distribution company (Gaslink Nigeria, Lagos Gas) who then manages retail distribution. P2 wholesales to distributor at USD 0.28–0.30/Nm³; distributor marks up to industrial end-users.

---

## 3. Gas Supply Agreement Structure

### 3.1 GSA Key Terms

| Term | Specification | Rationale |
|---|---|---|
| Agreement type | Take-or-pay supply agreement | Guarantees minimum revenue for debt service |
| Buyer | Nigerian Breweries (primary) or LAMATA (secondary) | Creditworthy industrial/state buyer |
| Volume | 5.5 MMNm³/year (90% of 6.1 MMNm³ production) | 10% buffer for maintenance/upgrading downtime |
| Take-or-pay minimum | 80% of contracted volume (4.4 MMNm³/year) | If buyer fails to take: Pay shortfall at contract price |
| Price mechanism | USD floor: USD 0.30/Nm³; escalation: 2% per year | Floor protects debt service; escalation protects from inflation |
| Currency | USD invoiced; NGN settled at official CBN rate | USD revenue; local billing |
| Term | 12 years (matching debt tenor) | Post-debt: convert to shorter spot-market agreements |
| Delivery point | Battery limit of Olusosun site (CNG tube trailer) or pipeline injection point | Buyer responsible for transport from site boundary |
| Gas specification | CH₄ ≥ 95%; H₂S ≤ 4 ppm; CO₂ ≤ 3%; Wobbe Index certified | Buyer requires fuel quality guarantee |
| Gas quality testing | Monthly independent lab test; annual Wobbe index certification | Dispute resolution reference |
| Force majeure | Standard ISDA-style; landfill resource decline NOT force majeure | Resource decline must be managed within contracted delivery |
| Delivery shortfall | 3 consecutive months < 70% of monthly contracted: Buyer may reduce ToP floor | Resource decline covenant protects buyer in extreme decline |

### 3.2 Pricing Framework

**Two-part pricing structure (analogous to PPA two-part tariff):**

**Part A — Availability/Capacity Charge:**
- USD 0.12/Nm³ of contracted daily capacity (payable whether or not buyer takes gas)
- Covers fixed OPEX + debt service principal component
- Equivalent to: USD 0.12 × 5,500,000/year × 80% minimum = USD 528,000/year guaranteed

**Part B — Commodity/Energy Charge:**
- USD 0.18/Nm³ of actual gas delivered
- Variable with actual production and delivery
- At full delivery: USD 0.18 × 5,500,000 = USD 990,000/year

**Total at full delivery:** USD 0.30/Nm³ × 5.5 MMNm³ = USD 1,650,000/year (gas revenue only)
**Minimum take-or-pay (80% + Part A on 100%):** USD 528,000 + USD 0.18 × 4,400,000 = USD 528,000 + USD 792,000 = **USD 1,320,000/year minimum guaranteed**

### 3.3 GSA vs. Carbon ERPA Interaction

DFI lenders will consider both:
1. **GSA minimum take-or-pay:** ~USD 1.32M/year (bankable at 80%)
2. **ERPA contracted carbon:** 50% of ~USD 632,736/year = ~USD 316,000/year

**Combined bankable revenue: USD 1,636,000/year (Years 1–5)**

With CAPEX USD 5.4M and 65% debt (USD 3.51M), annual debt service ~USD 460,000/year at 8% over 12 years.

**DSCR: USD 1,636,000 / USD 460,000 = 3.55x** — very strong; P2 is the most financially robust project in the pipeline.

---

## 4. Creditworthiness Assessment — Key Buyers

### 4.1 Nigerian Breweries Plc (Heineken NV subsidiary)

| Criterion | Assessment |
|---|---|
| Credit rating | BB+ (GCR Nigeria); Heineken NV: BBB (Moody's/S&P) |
| Revenue | NGN 500B+/year (2024); strong FCF |
| Gas dependency | Process-critical (brewing uses gas for pasteurisation + steam) |
| Willingness to sign long-term GSA | Yes — aligns with Heineken NV 2030 sustainability targets (renewable energy) |
| DFI acceptability | Yes — Heineken NV parent guarantee makes NB bankable as GSA counterparty |
| Recommended enhancement | Heineken NV parent guarantee letter for NB Nigeria payment obligations |

### 4.2 LAMATA (Lagos State Government entity)

| Criterion | Assessment |
|---|---|
| Credit rating | Lagos State: A- (GCR); LAMATA: Unrated standalone |
| Revenue source | Lagos State government appropriation + fare box revenue |
| Gas dependency | CNG for operational buses (critical public service) |
| Willingness | Aligned with Lagos Clean Air Policy (CNG BRT is policy priority) |
| DFI acceptability | Requires LASG irrevocable payment guarantee + GSA assigned to state budget line |
| Risk | Payment delays common in Nigerian state government; DFI will not accept without guarantee |
| Recommended enhancement | LASG Ministry of Finance guarantee; or InfraCredit partial credit guarantee |

### 4.3 Gaslink Nigeria (CNG Distribution)

| Criterion | Assessment |
|---|---|
| Business | Independent CNG distributor; wholesale and retail gas distribution |
| Revenue | Private company; audited accounts required |
| DFI acceptability | Unlikely without credit enhancement (private company; no long-term trading history) |
| Recommended use | As secondary buyer for spot volumes (not as primary bankable GSA counterparty) |

**Primary recommendation: Nigerian Breweries as GSA counterparty with Heineken NV parent guarantee.**

---

## 5. Direct Agreement with Lenders

As with P1 PPA, the P2 GSA must include a **lender direct agreement (DA)**:
- Buyer acknowledges DFI lender's interest in GSA
- Buyer notifies lenders before exercising any termination right
- Lenders have cure period (90 days) to remedy developer default before buyer can terminate
- Developer defaults: Gas quality failure; delivery shortfall > 6 months; insolvency
- Buyer step-in: If developer unable to perform, lender can appoint replacement operator

---

## 6. Carbon ERPA — Interaction with Gas Sales

**P2 earns carbon credits on CH₄ destroyed in the upgrading process** (both product gas and permeate stream CH₄ counted). The ERPA buyer is different from the gas buyer:
- Gas buyer: Nigerian Breweries (process fuel)
- Carbon buyer: European corporate or carbon fund

**No double-counting concern:** Gas buyer gets fuel value; carbon buyer gets GHG destruction certificate. These are separate instruments with different counterparties. Verra registry records credits; gas buyer invoice records fuel delivered.

**Interaction risk:** If Nigerian Breweries burns RNG and claims Scope 2 renewable energy credit (reducing their reported emissions), this is the buyer's voluntary claim and does not affect the developer's VCS credits (which are issued for methane destruction at the landfill, not for downstream fuel use). VCS credits are upstream; Heineken NV claims are downstream — no conflict under current VCS accounting rules.

---

*Document version 1.0 — March 2026*
