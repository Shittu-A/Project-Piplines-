# 04-06 — Carbon Offtake and Forward Sale Guide
*Last updated: March 2026 | Part of: 04-carbon series*
*Depends on: 04-01, 04-02*

---

## 1. Purpose

Carbon credits do not sell themselves — they require an active sales strategy and a structured offtake agreement. This document covers how to sell Nigerian waste methane carbon credits, how to structure an Emission Reduction Purchase Agreement (ERPA), and how to navigate the spot vs forward sale decision.

---

## 2. Carbon Sales Process

### Step 1: Market Sounding (Development Stage, Month 6–12)

Before the PDD is complete, approach 5–8 potential buyers with a project brief (2–3 pages):
- Project location, type, and scale
- Estimated credit volume and vintage schedule
- Standard and methodology (VCS or GS)
- Co-benefits (SDG labels, CCB if applicable)
- Indicative project timeline (when first credits expected)

Collect indicative price offers and buyer preferences. This market sounding:
- Validates the credit price assumption in the financial model
- Identifies the most interested buyers for follow-up
- Provides market intelligence on buyer requirements (credit specification, delivery timing, advance payment terms)

### Step 2: Non-Binding Letter of Intent (LOI) (Month 12–18)

With 2–3 shortlisted buyers, exchange non-binding LOIs confirming:
- Indicative volume (tCO₂e per year over X years)
- Indicative price range
- Standard and methodology
- Willingness to negotiate a forward purchase agreement

LOIs are not bankable — lenders require binding agreements. But they demonstrate buyer interest and support the carbon revenue assumption in the financial model.

### Step 3: Binding Carbon Offtake Agreement / ERPA (Month 18–24)

Negotiate and execute a binding Emission Reduction Purchase Agreement (ERPA) or Carbon Offtake Agreement with the primary buyer. This agreement:
- Is a bankable contract (can be assigned to lenders)
- Defines the forward sale volume, price, specification, and delivery terms
- Provides the revenue certainty that allows lenders to credit 50% of contracted carbon revenue in DSCR

---

## 3. ERPA — Key Terms

### 3.1 Parties

- **Seller:** Project SPV (or developer acting as seller with delivery obligation from SPV)
- **Buyer:** Corporate buyer, carbon trader, or aggregator

### 3.2 Credit Specification

| Parameter | Specification |
|---|---|
| Standard | Verra VCS (VCUs) or Gold Standard (GS-VERs) |
| Methodology | [Specific methodology ID, e.g., ACM0001 v17+] |
| Project | [Project name and Verra/GS registry ID] |
| Vintage | Credits generated from [Year X] onwards |
| Certification label | CCB Gold level (if applicable) |
| Retirement | Buyer retires credits in the buyer's name with agreed retirement reason |

### 3.3 Volume and Delivery Schedule

| Year | Contracted Volume (tCO₂e) | Delivery Window |
|---|---|---|
| Year 2 (first issuance) | [X,XXX] | Q1–Q2 of verification completion |
| Year 3 | [X,XXX] | Q1–Q2 |
| ... | ... | ... |
| Year 10 | [X,XXX] | Q1–Q2 |

**Annual volume uncertainty:** Each year's contracted volume is subject to ±15% delivery tolerance. If actual verified credits fall below the contracted volume, the Seller delivers what is available; any shortfall over 15% triggers the delivery failure provisions.

### 3.4 Pricing

**Fixed price model (recommended for bankability):**
```
Price per tCO₂e: USD [X.XX] — fixed for [Year 1–5]
Annual escalation: [2%] per year from Year 6
```

**Floating with floor model (if buyer prefers):**
```
Price: Market price (Xpansiv CBL benchmark for equivalent credits)
Floor: USD [Y.YY] per tCO₂e (guaranteed minimum)
Ceiling: Market price (no cap)
```

The fixed price model is preferred for financial close because:
- Lenders can include contracted carbon revenue in DSCR at the agreed price
- Eliminates revenue volatility risk for carbon stream
- Simpler to model and audit

### 3.5 Payment Terms

**Pre-issuance advance (if negotiated):**
- Buyer advances USD [X] per tCO₂e of contracted volume before issuance
- Advance treated as a prepayment; deducted from invoices as credits are delivered
- Advance secured by delivery commitment from Seller; repayment obligation if credits not delivered

**Post-issuance payment:**
- Seller delivers verified credits to Buyer's registry account
- Seller issues invoice within 5 business days of delivery
- Buyer pays within 30 days of invoice

### 3.6 Delivery Failure

**Minor shortfall (< 15% of contracted annual volume):**
- No penalty; Buyer accepts reduced delivery
- Shortfall carried forward to next delivery period

**Material shortfall (15–35% of contracted volume):**
- Seller makes commercially reasonable efforts to source replacement credits of equivalent specification from another project within the same standard
- If replacement not available within 90 days: cash compensation at contracted price per tonne shortfall

**Force majeure shortfall:**
- If shortfall caused by a force majeure event at the project (not market conditions), the delivery obligation is suspended for the duration of the FM event
- Credits lost during FM are not required to be replaced

**Persistent failure (> 35% shortfall for 2+ consecutive years):**
- Buyer may terminate the agreement; no further delivery obligation
- Seller refunds any pre-issuance advances not yet covered by delivered credits

### 3.7 Change of Law / Article 6 Transition

Include a provision:
*"If Article 6.2 of the Paris Agreement becomes applicable to the Project through a Letter of Authorisation issued by the Government of Nigeria, and if such authorisation would require a corresponding adjustment to Nigeria's NDC accounting for credits sold under this Agreement, the parties shall negotiate in good faith to either: (a) obtain the necessary authorisation for past and future deliveries; or (b) adjust the delivery terms to reflect the changed legal context. Until such agreement is reached, deliveries continue on the existing voluntary market basis."*

### 3.8 Assignment and Lender Step-In

The ERPA must be assignable to the lenders as security:
- Seller may assign its rights and obligations under the ERPA to the lenders without Buyer consent (or with consent not unreasonably withheld)
- Buyer executes a direct agreement with the lenders confirming:
  - Buyer will not terminate the ERPA during a 60-day cure period following notice of Seller default
  - Buyer will accept performance of the ERPA by the lenders or a nominated substitute Seller during the cure period
  - Buyer will notify lenders simultaneously with any default notice to Seller

---

## 4. Buyer Due Diligence

Before executing an ERPA, conduct basic due diligence on the buyer:
- **Corporate registration:** Verify the buyer entity exists and is in good standing
- **Parent company:** Identify the ultimate parent; assess group credit quality
- **Track record:** Have they purchased and retired carbon credits before? Check GS or Verra registry for past retirements
- **Creditworthiness:** For advance payments, require a bank guarantee or letter of credit from the buyer's bank if the buyer is not investment-grade
- **Sanctions screening:** Run the buyer entity and key personnel through OFAC, UN, and EU sanctions lists

---

## 5. Spot Market Sales Strategy

Credits not forward-sold are sold on the spot market post-issuance. Strategy:

**Platforms:**
- Xpansiv CBL (Carbon Bidding Layer): The primary global OTC marketplace for voluntary carbon credits; lists VCUs and GS-VERs
- ACX (AirCarbon Exchange): Singapore-based; growing African participation
- Direct bilateral: Directly to corporate buyers for retirement; higher price than trading platform

**Timing:** Sell in tranches over the year rather than all at once to avoid depressing the spot price for a given credit type. Coordinate with other sellers to understand market supply.

**Price discovery:** Monitor Xpansiv CBL daily pricing for comparable credits (same standard, methodology, vintage, project type). Use as reference for direct bilateral negotiations.

**Broker engagement:** For credits with limited direct corporate buyer interest (e.g., WWTP biogas, small closed landfill), engage carbon brokers to access their buyer networks:
- South Pole: Strong Africa programme; reasonable margins
- Respira International: Specialist in high-quality voluntary credits; London-based
- 3Degrees: Strong US corporate buyer relationships
- Broker commission: typically 5–10% of gross credit value

---

## 6. Pre-Issuance Financing

Some carbon aggregators and specialist lenders offer pre-issuance carbon financing — advancing cash to the project against future credit delivery. This can improve project cashflows in Year 1–2 before first verification.

**Structure:**
- Lender advances USD X per tCO₂e of contracted credits
- Advance is secured by: (1) delivery obligation from project; (2) assignment of ERPA to lender; (3) step-in right if project underperforms
- Advance repaid as credits are delivered and sold (or at a fixed repayment schedule)
- Interest rate: 8–15% per annum (reflects pre-issuance delivery risk)

**Providers:**
- Respira International (offers pre-issuance financing for quality projects)
- Ecosystem Marketplace-tracked specialist lenders
- Some DFI facilities (e.g., IFC carbon finance facilities)

**Lender treatment:** Main project lenders will want to review and consent to any pre-issuance carbon financing arrangement — it affects the security and the project cashflows. Build this into the conditions precedent and lender consent provisions.

---

*Document version 1.0 — March 2026*
