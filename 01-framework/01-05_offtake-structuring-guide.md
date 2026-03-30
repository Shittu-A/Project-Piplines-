# 01-05 — Offtake Structuring Guide
*Last updated: March 2026 | Part of: 01-framework series*
*Depends on: 00-03, 00-04*

---

## 1. Purpose

The offtake agreement is the revenue contract — it converts the project's physical output (electricity, gas, transport fuel) into contracted cashflows that support debt service. This guide covers the structure, key terms, and Nigerian-specific considerations for each offtake type across the 7 projects.

**Consistent position:** Industrial captive PPAs are the primary bankable offtake structure for electricity in Nigeria. DISCO offtake is secondary and requires credit enhancement. Bilateral industrial gas supply agreements are the only currently viable route for biomethane sales.

---

## 2. Power Purchase Agreement (PPA) — P1, P4, P5, P6

### 2.1 Captive Industrial PPA — Structure

The industrial captive PPA is a direct bilateral agreement between the project SPV (generator) and a creditworthy industrial or commercial electricity consumer. The power is delivered either:
- **Direct wire (preferred):** Generator connected directly to consumer's facility by a dedicated cable; no DISCO network involved; maximum payment security
- **Wheeled through DISCO network:** Power flows through DISCO infrastructure; DISCO charges wheeling fee; some payment exposure to DISCO for the wheeling component (limited)

### 2.2 PPA Key Terms

**Contracted Capacity (MW)**
The amount of capacity the generator commits to make available. Must be achievable given the plant's technical design and feedstock availability. Set at ≥ 90% of nameplate capacity to reflect realistic availability.

**Capacity Charge**
A fixed monthly payment by the offtaker to the generator for making capacity available, regardless of dispatch. Expressed as NGN X,XXX per contracted kW per month. The capacity charge covers fixed costs — loan principal and interest, fixed O&M, management fee, insurance. This is the most important charge for debt serviceability.

USD-indexed capacity charge formula:
`Capacity Charge (NGN) = [Base USD Rate × Contracted kW] × [CBN Official Rate at billing date]`

**Energy Charge**
A variable payment per kWh of electricity actually delivered. Covers variable costs (fuel-equivalent consumables, variable O&M). Set at a level that reflects actual variable cost + margin.

**Take-or-Pay Obligation**
The offtaker must pay the capacity charge whether or not it dispatches the power, and must take a minimum annual energy quantity (typically 80–90% of contracted capacity × hours). Take-or-pay protects the generator's revenue floor and debt service from offtaker operational variability.

**Availability Guarantee**
The generator commits to making capacity available for ≥ X% of hours in a year (target: 90–92%). If availability falls below the guarantee, the generator faces a payment reduction or LD.

**Term**
Minimum 10 years; 12–15 years preferred to match or exceed debt tenor. Include 2–3 year extension options exercisable by either party.

**Currency and FX**
- All charges USD-indexed: base rate set in USD; billing in NGN at CBN official rate on billing date
- Annual escalation: USD base rate escalated at 2–3% per year (US CPI); NGN billing amount reflects both USD escalation and FX movement
- FX review: if CBN official rate diverges more than 20% from parallel rate for 3+ consecutive months, either party may request tariff review

**Grid Connection (for wheeled arrangements)**
- The developer obtains NERC generation licence; files for eligible customer designation for the offtaker
- Wheeling agreement with DISCO: DISCO charged a regulated wheeling tariff; developer and offtaker share this cost as agreed
- Grid connection capital cost: typically developer's responsibility up to the delivery point; DISCO's distribution infrastructure used thereafter

**Termination and Breakage Fee**
- Offtaker voluntary termination: breakage fee = outstanding debt balance at time of termination plus X months of capacity charge
- Generator termination for default: developer can terminate after cure period; offtaker pays breakage fee
- Change of control of offtaker: generator consent required; not to be unreasonably withheld if replacement entity is creditworthy

**Metering**
Fiscal meters at the delivery point, calibrated every 12 months by NEMSA (Nigerian Electricity Management Services Agency) or approved metering company. Independent meter reading; billing based on fiscal meter data.

**Step-in Rights (Lenders)**
Lenders' step-in right on generator default must be acknowledged and accepted by the offtaker in a direct agreement with lenders. Offtaker commits not to terminate the PPA for a cure period (typically 60–90 days) while lenders exercise step-in.

### 2.3 Creditworthy Offtakers — Assessment Framework

For a PPA to be bankable, the DFI lender must accept the offtaker's credit. Assessment criteria:
- **Multinational subsidiary:** Parent guarantee from investment-grade parent preferred (Heineken, Guinness/Diageo, Coca-Cola, Lafarge/Holcim, Nestlé) — bankable
- **Large Nigerian conglomerate (Dangote Group, BUA Group):** Acceptable with audited accounts; strong balance sheet required; lender may request parent guarantee or performance bond
- **Nigerian corporate (listed):** Acceptable with 3 years audited accounts; NSE-listed companies preferred; FIRS tax clearance required
- **State-owned enterprise:** Generally not acceptable as primary offtaker without sovereign/DFI credit enhancement; exception: NNPC subsidiaries which are creditworthy
- **DISCO:** Not acceptable without credit enhancement (see Section 3)

### 2.4 DISCO Offtake — With Credit Enhancement

If DISCO offtake is pursued (as secondary or backup), the following credit enhancement tools apply:

| Tool | Provider | How It Works |
|---|---|---|
| Irrevocable Payment Undertaking (IPU) | NBET (Nigerian Bulk Electricity Trading) | NBET guarantees DISCO payment; adds federal government backing |
| Escrow Account | Commercial bank | DISCO prepays 3–6 months of capacity charges into escrow; drawn by generator if DISCO defaults |
| Partial Risk Guarantee (PRG) | GuarantCo / MIGA | Guarantees DISCO payment obligations; lenders accept DISCO offtake with guarantee |
| Letter of Credit | DISCO's bank | Standby L/C covering 6 months of payments; callable by generator on default |

Even with credit enhancement, DISCO offtake typically commands a lower PPA price than industrial captive due to the perceived risk and the cost of credit enhancement.

---

## 3. Gas Sales Agreement (GSA) — P2, P4 (gas route), P5 (gas route)

### 3.1 Structure

Bilateral off-pipeline gas supply agreement between the project SPV (seller) and an industrial gas consumer (buyer). The biomethane is delivered to the buyer's facility via:
- Dedicated pipeline (direct connection — highest security; viable if buyer is within 1–5 km)
- Tube trailer (compressed biomethane trucked to buyer's site — viable up to 50–100 km)

### 3.2 GSA Key Terms

**Gas Quality Specification**
Bilaterally agreed specification (no national standard exists for biomethane in Nigeria):
- CH₄ content: ≥ 95% (minimum); ≥ 97% preferred by industrial users
- CO₂: ≤ 3%
- H₂S: ≤ 4 ppm (critical for glass furnaces, boilers)
- Moisture dewpoint: ≤ −5°C at supply pressure
- Oxygen: ≤ 0.5%
- Calorific value: Consistent with buyer's burner design

**Volume and Delivery**
- Contracted annual delivery volume (Nm³/year or MMBtu/year)
- Daily delivery schedule (continuous pipeline delivery or tube trailer delivery schedule)
- Take-or-pay: buyer commits to pay for minimum 80–85% of contracted annual volume
- Delivery point: buyer's facility inlet or tube trailer unloading station

**Price**
- Fixed or indexed price in USD/MMBtu (USD pricing preferred for gas sales)
- Benchmark pricing: GACN spot gas price or a fixed premium over NNPC domestic regulated price
- Target range: USD 5.00–7.50/MMBtu for biomethane (premium over pipeline gas; significant discount to diesel equivalent)
- Annual escalation: US CPI or agreed fixed % (2–3% per year)

**Measurement**
Fiscal metering at delivery point. For tube trailer delivery: weighbridge/pressure metering at loading and unloading points.

**Sustainability Certification (Future)**
Include a provision for future ISCC or Gold Standard biomethane certification if/when a Nigerian biomethane certification framework is established, with the option for the buyer to receive a certified green gas claim in exchange for a price premium.

---

## 4. Fleet Fuel Supply Agreement — P3 (CBG/LBG)

### 4.1 Structure

The P3 project produces compressed biomethane (CBG) or liquefied biomethane (LBG) as a transport fuel. The Fuel Supply Agreement governs sale of CBG/LBG to fleet operators (bus fleets, logistics companies, waste collection vehicles).

### 4.2 Target Fleet Operators in Nigeria

| Operator | Fleet Type | Size | Location | Contact Route |
|---|---|---|---|---|
| Lagos State Bus Service (LBSL / LAGBUS) | CNG/diesel buses (transitioning) | 500–1,000 buses | Lagos | Lagos State Ministry of Transport |
| Primero Transport Services | BRT buses | 450+ buses | Lagos | Corporate |
| Dangote Transport | Long-haul trucks | 3,000+ trucks | National | Corporate (Dangote Group) |
| Julius Berger Nigeria | Construction logistics fleet | 500+ | National | Corporate |
| DHL Nigeria / UPS Nigeria | Delivery vehicles | 100–500 | Lagos, Abuja | Corporate (international parent) |
| Ilorin KMDA / KEKE operators | Urban transit | Variable | Kano, others | State government |
| LAWMA refuse collection fleet | Refuse trucks | 200+ | Lagos | LAWMA |

### 4.3 Key Terms

**Fuel Price**
- CBG price: NGN/kg, USD-indexed
- Target: USD 0.60–0.90/kg CBG (equivalent to ~USD 12–18/MMBtu — competitive with diesel at USD 0.55–0.70/litre equivalent energy basis)
- Fleet operators see 20–40% fuel cost reduction vs diesel
- Annual escalation: linked to diesel pump price or USD CPI

**Volume**
- Minimum monthly offtake (kg/month) committed by fleet operator
- Seasonal variation allowance (± 15%)
- Flexibility provisions for fleet expansion

**Delivery / Dispensing Infrastructure**
- On-site dispensing station at depot: developer installs and operates dispensing equipment; fleet operator pays per kg dispensed
- Or: tube trailer CBG delivery to fleet depot; depot has own pressure reduction and dispensing equipment

**Vehicle Compatibility**
Fleet vehicles must be certified for CNG/CBG use (retrofit or OEM CNG vehicles). The agreement should include a vehicle compliance provision; fleet operator is responsible for vehicle conversions.

---

## 5. Carbon Offtake Agreement

Carbon credits are sold separately from energy or gas offtake. For project bankability (particularly P7), a contracted carbon offtake agreement with a creditworthy buyer is required.

### 5.1 Structure

The Carbon Offtake Agreement (COA) or Emission Reduction Purchase Agreement (ERPA) governs:
- Forward sale of Verified Carbon Units (VCUs) or GS-VERs before issuance
- Delivery schedule (typically annual tranches, post-verification)
- Price (fixed USD/tCO₂e or floating with floor)

### 5.2 Key Terms

**Volume Commitment**
- Seller commits to deliver X tCO₂e per year for Y years
- Delivery subject to successful verification by accredited DOE
- Force majeure on delivery if project force majeure event

**Credit Specification**
- Standard: Verra VCS (VCU) or Gold Standard (GS-VER)
- Methodology: specified (e.g., ACM0001 v17 or later)
- Project registration: confirmed before signing
- Vintage: credits must be from project start date or after

**Price**
- Fixed price (preferred by buyers): USD X/tCO₂e for full contract term
- Floating with floor: Spot market price (Xpansiv CBL benchmark) with floor of USD Y/tCO₂e
- Typical fixed price for forward sale of Nigerian waste methane VCS credits: USD 8–14/tCO₂e
- For Gold Standard credits: USD 12–20/tCO₂e

**Delivery Failure**
If the project fails to deliver contracted credits (due to project underperformance, not force majeure):
- First recourse: replacement credits from same standard and similar project type
- Second recourse: cash repayment at contracted price × shortfall volume
- Persistent failure may trigger contract termination

**Assignment to Lenders**
The COA must be assignable to lenders as security. Buyers must consent to a direct agreement with lenders giving step-in rights.

### 5.3 Lender Treatment of Carbon Revenue

Critically, DFI lenders do not treat carbon revenue the same as energy revenue in DSCR calculations:

| Lender | Carbon Revenue Treatment in DSCR |
|---|---|
| IFC | 50% haircut on contracted carbon revenue; 0% on uncontracted |
| AfDB | Similar to IFC; case-by-case |
| AFC | Case-by-case; generally 50% haircut |
| Commercial banks | Often exclude entirely from DSCR base case |

This treatment means: **energy/gate fee revenue must be sufficient for DSCR ≥ 1.3x at base case (without or with haircut-carbon only).** Carbon revenue improves equity IRR but is not relied upon for debt service in the base case — except for P7 where a contracted forward sale with a creditworthy buyer can substitute for energy offtake.

---

## 6. Offtake Sequencing — Development Timeline

Offtake agreements take time to negotiate. Start offtake development in parallel with permitting — not after.

| Milestone | Target Timing |
|---|---|
| Identify 3–5 target offtakers per project | Month 2–4 from project initiation |
| Conduct offtaker meetings; present project overview | Month 3–6 |
| Exchange heads of terms / non-binding MoU | Month 6–9 |
| Negotiate term sheet | Month 9–14 |
| Execute binding PPA/GSA | Month 14–22 |
| Offtake agreement ready for financial close | Month 18–24 |

Allow 6–12 months of negotiation time per PPA with an industrial offtaker. Multinational subsidiaries (Heineken, Lafarge) require approval from regional or global HQ — factor in additional time for internal sign-off.

---

*Document version 1.0 — March 2026*
*Next documents: 03-01_financial-model-master-guide.md, 03-04_revenue-assumptions-nigeria-pricing.md, 04-01_carbon-market-strategy.md*
