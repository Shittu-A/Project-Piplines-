# P5-04 — Offtake and Contract Structure: Food Waste AD
*Last updated: March 2026 | Part of: 02-projects/P5-FoodWaste-AD*

---

## 1. Contract Architecture Overview

P5 food waste AD has the most integrated commercial structure of all 7 project types. The anchor brewery is simultaneously:
- **Feedstock supplier** (spent grain, effluent) — covered by Waste and Effluent Supply Agreement (WESA)
- **Electricity offtaker** (PPA)
- **Heat offtaker** (Heat Supply Agreement or bundled in PPA)
- **Potential carbon credit buyer** (ERPA — Heineken/Diageo have corporate carbon purchase programmes)

This concentration in one counterparty reduces transaction costs but creates commercial risk concentration. Structure to maximise brewery engagement while maintaining sufficient independence for lender comfort.

---

## 2. Waste and Effluent Supply Agreement (WESA)

### 2.1 WESA Terms

| Term | Specification |
|---|---|
| Parties | Developer (SPV) ↔ Nigerian Breweries / Guinness Nigeria |
| Scope | Spent grain delivery + brewery effluent pipeline access |
| Annual volume | Minimum 80% of design annual spent grain output |
| Effluent volume | Minimum 1,200 m³/day brewery effluent; COD ≥ 1,200 mg/L |
| Developer commitment | Collect spent grain at brewery gate; transport to AD facility at developer's cost |
| Price for spent grain | NGN 0 (collected for free; developer provides logistics) |
| Price for effluent | NGN 0 (effluent pre-treatment is developer's value-add service to brewery) |
| Effluent quality | Brewery does NOT guarantee effluent quality (brewery is not responsible for AD performance) |
| Minimum volume clause | Brewery production halts > 30 days: deficiency payment OR supply agreement suspended |
| Assignment | WESA assignable to lenders with brewery parent consent |
| Governing law | Nigerian law; London arbitration |
| Term | 20 years |

**Parent company guarantee:**
- For Nigerian Breweries (Heineken NV): Parent guarantee from Heineken NV (Amsterdam) for WESA obligations
- This is critical for lender bankability — Nigerian subsidiary alone has insufficient balance sheet for 20-year DFI guarantee
- Heineken NV is investment grade (S&P BBB); DFI-acceptable

### 2.2 WESA Incentive Structure for Brewery

The brewery's motivation to sign WESA (beyond regulatory requirements):

| Brewery benefit | Value | Notes |
|---|---|---|
| Electricity from PPA | 25–35% below DISCO grid cost | USD cost savings on energy bill |
| Brewery effluent treatment | Avoids fines from LASEPA for non-compliance | NGN regulatory compliance cost |
| Spent grain logistics | Developer collects; brewery saves logistics management | Efficiency benefit |
| Carbon credits (Scope 3) | Quantified Scope 3 reduction from waste diversion | Heineken 2030 carbon targets |
| Animal feed alternative | AD maintains alternative to animal feed market (price support for farmers; ESG narrative) | Heineken Nigeria community impact |

**Commercial framing:** Present to Heineken Nigeria Sustainability + Finance teams together. Frame as integrated circular economy partnership, not waste disposal.

---

## 3. Power Purchase Agreement (PPA)

### 3.1 PPA Terms

| Term | Specification |
|---|---|
| Offtaker | Nigerian Breweries; Heineken NV parent guarantee |
| Term | 15 years from COD |
| Firm capacity | 1,200 kW (N-1 basis: 2 × J320/J420 with one as standby) |
| Take-or-pay | 85% of annual contracted generation |
| Energy charge | USD 0.095/kWh (initial) + USD CPI 2.5%/year cap |
| Capacity charge | USD 9.50/kW-month |
| Currency | USD-indexed; NGN billing at CBN rate |
| Delivery point | Brewery main LV distribution board or 11kV intake substation |
| Direct wire | Developer lays 11kV cable (or LV) from generator to brewery boundary |
| Parent guarantee | Heineken NV guarantee of all PPA payment obligations |

**PPA combined with heat supply:**
- Option A: Separate heat supply agreement at USD 0.04/kWh thermal
- Option B: Bundle heat into PPA (lower USD/kWh electricity rate; higher perceived value)
- Recommended: Option B (simpler; fewer contracts; heat metering included in PPA schedule)

**Annual PPA revenue (1.5 MW net; 92% availability):**
```
1,200 kW capacity × USD 9.50/kW-month × 12 = USD 136,800/year (capacity)
1,200 kW × 8,059 hr × USD 0.095 = USD 919,134/year (energy)
Total Year 3 PPA: USD 1,055,934/year
```

Note: Revised from P5-01 to reflect corrected project scale (1.5 MW vs. 2.5 MW after biogas yield reconciliation).

### 3.2 Brewery Creditworthiness Assessment

**Nigerian Breweries Plc:**
- Listed on NSE: Credit visible to Nigerian investors
- Heineken NV parent (Amsterdam): Rated BBB by S&P
- Nigerian Breweries FY revenues: ~NGN 450B/year (FY2024)
- Net margin: 8–12% (strong; brewery margins in Nigeria are healthy despite FX headwinds)
- DFI acceptance: IFC has financed Heineken-linked projects across Africa; knows the business

**Process:**
1. Obtain 3 years audited financial statements (NIGERIAN BREWERIES plc — publicly available)
2. Heineken NV guarantee: Request from Heineken Treasury/Legal; requires Heineken NV Board resolution
3. Nigerian Breweries corporate resolution: Board-level authorisation for 20-year PPA + WESA

---

## 4. Market Waste Gate Fee Agreement

| Term | Specification |
|---|---|
| Counterparty | Lagos State Market Authority (LASG) OR direct with Mile 12 Market Management |
| Volume | 100 t/day minimum |
| Gate fee | NGN 3,000/tonne (LASG pays developer for waste acceptance) |
| Payment | Monthly by bank transfer; LASG budget allocation |
| Quality | OFMSW fraction ≥ 60%; moisture 75–90%; reject contaminated loads |
| Term | 5 years minimum (shorter than brewery agreement; market authority less creditworthy) |

LASG market authority payment is the weakest revenue stream — treat as supplementary (do not include in DSCR calculation unless ISPO mechanism is in place).

---

## 5. Carbon ERPA (GS)

### 5.1 Buyer Identification

The brewery anchor model creates an opportunity for a **vertically integrated carbon transaction**:
- Developer generates GS food waste AD carbon credits
- Heineken NV (offtaker parent) purchases GS credits for Scope 3 reporting
- Heineken NV has published science-based targets; annually purchases corporate carbon credits

**Target:** Propose to Heineken NV Sustainability team that they purchase the GS credits from this project as their preferred Scope 3 food waste reduction claim.
- Price: USD 20–25/tCO₂e (premium for directly linked supply chain project)
- Advantage: No third-party buyer needed; transaction cost minimal; credit story is extremely strong (Heineken supply chain waste → biogas → renewable energy back to Heineken factory)

### 5.2 ERPA Structure (if Heineken purchases)

| Term | Value |
|---|---|
| Buyer | Heineken NV |
| Credit standard | Gold Standard |
| Volume | 25,000 tCO₂e/year (50% of annual production) |
| Price | USD 22/tCO₂e (fixed; Year 1–5); USD CPI escalation thereafter |
| Delivery schedule | Annual; 12 months after verification |
| Term | 10 years |
| GS vintage | All credits from project registration; no vintage restriction |
| Article 6 transition | Automatic transition to ITMO if Heineken NV Netherlands Government (Dutch bilateral) executes ITMO agreement with Nigeria |

---

## 6. Digestate/Biofertiliser Offtake

### 6.1 Biofertiliser Marketing Strategy

| Channel | Volume | Price | Notes |
|---|---|---|---|
| Agricultural cooperatives (Oyo State) | 5,000 t/year | NGN 6,000/t | Bulk; liquid or dry; annual supply agreement |
| Nigerian Breweries farmer supply chain | 2,000 t/year | NGN 0 (free; as part of Heineken CSR programme) | Heineken Brewing a Better World; soil health initiative |
| Bagged retail (25 kg bags) | 1,000 t/year | NGN 12,000/t | Premium market; Oyo State garden centres + urban farmers |

**Annual biofertiliser revenue (base case):**
```
5,000 t × NGN 6,000 = NGN 30M = USD 18,750
2,000 t × NGN 0 = USD 0
1,000 t × NGN 12,000 = NGN 12M = USD 7,500
Total: USD 26,250/year
```

Biofertiliser is a supplementary revenue stream. Include as upside in financial model; exclude from DSCR calculation.

---

## 7. Revenue Summary (Revised for 1.5 MW, 300 t/day)

| Revenue stream | Annual (USD) | For DSCR (USD) |
|---|---|---|
| PPA electricity to brewery | USD 1,055,934 | USD 1,055,934 |
| Heat supply to brewery (bundled) | USD 100,000 | USD 100,000 |
| Market waste gate fee | USD 68,438 | USD 0 (excluded; LASG risk) |
| GS carbon — contracted (Heineken) | USD 550,000 | USD 275,000 (50% haircut) |
| GS carbon — spot | USD 200,000 | USD 0 |
| Biofertiliser | USD 26,250 | USD 0 |
| **Total** | **USD 2,000,622** | **USD 1,430,934** |

---

*Document version 1.0 — March 2026*
