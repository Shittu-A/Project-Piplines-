# 01-01 — Bankability Framework
*Last updated: March 2026 | Part of: 01-framework series*
*Depends on: 00-03, 00-06*

---

## 1. What Bankability Means in This Pipeline

A project is bankable when it can attract project finance — specifically, when a commercial or development finance institution lender is willing to commit senior debt on a limited recourse basis, looking primarily to the project's own contracted cashflows (not the developer's balance sheet) for repayment.

For Nigerian waste methane projects, bankability is the primary design constraint. It determines:
- Which offtake structures are acceptable (industrial captive PPA vs DISCO)
- Which technology choices are permissible (proven, commercially mature only)
- Which contract terms are required (take-or-pay, minimum volume guarantees)
- How carbon revenue is treated (secondary/haircut, not load-bearing)
- What financial metrics the project must achieve (DSCR ≥ 1.3x, equity IRR 15–25%)

Every decision in project development should be tested against the bankability standard. A technically sound project that cannot attract debt financing is not viable in this pipeline.

---

## 2. The Seven Pillars of Bankability

### Pillar 1 — Feedstock Security

Lenders need confidence that the project's fuel (landfill gas, waste, biogas) will be available in the contracted volumes throughout the loan tenor.

**Requirements:**
- Long-term feedstock supply agreement (minimum 10 years; preferably 15–20 years, matching or exceeding debt tenor)
- Volume guarantee: minimum daily/annual tonnage or gas volume committed by the feedstock provider
- Quality specification: composition, moisture content, H₂S and siloxane levels (for LFG)
- Step-in rights for lenders if feedstock supplier defaults
- Feedstock diversification provisions (multiple sources preferred over single source)
- Independent technical assessment of feedstock resource (for LFG: LandGEM or TNO model run by qualified engineer; for AD: BMP testing of representative feedstock samples)

**Nigerian context:**
- Municipal waste supply agreements must be with the relevant state authority or LAWMA — counterparty creditworthiness is a concern
- Require minimum volume guarantees with penalty provisions for shortfall
- For landfill gas: the gas rights and site access agreement with the landfill owner is the feedstock security instrument
- Informal waste sector competition for recyclables at landfill sites can affect waste composition — model conservatively

### Pillar 2 — Offtake Security

Revenue certainty is the foundation of debt repayment. Lenders will not advance funds against uncontracted or spot-market revenues.

**Requirements:**
- Long-term offtake agreement (PPA, gas sales agreement, or fuel supply contract) with a term ≥ debt tenor
- Creditworthy offtaker — investment-grade or equivalent rating preferred; local-currency corporate with audited accounts at minimum
- Take-or-pay provision: minimum annual energy or volume commitment (typically 85–90% of contracted capacity)
- Price floor or fixed price: lenders require price certainty; USD-indexed pricing preferred in Nigerian context to mitigate NGN devaluation risk
- Step-in rights for lenders on offtaker default

**Nigerian context — the DISCO problem:**
DISCOs are not acceptable as standalone primary offtakers for project finance without credit enhancement. For electricity-generating projects:
- **Primary structure:** Industrial captive PPA with a creditworthy corporate (brewery, cement, telecom, food processing) — this is the bankable route
- **Secondary structure:** DISCO offtake is acceptable as a backup or supplementary revenue stream only if GuarantCo, MIGA, or an escrow/payment security arrangement is in place
- **Eligible customer framework:** A NERC eligible customer PPA with direct wire connection eliminates DISCO payment risk on the energy charge; wheeling arrangements still carry some DISCO risk on the network fee component

For gas sales (P2 projects): bilateral industrial gas supply agreements with creditworthy manufacturers are the bankable structure.

### Pillar 3 — Technology Risk Mitigation

Lenders finance proven, commercially mature technologies with operating references. First-of-a-kind technology is not bankable without exceptional mitigation measures.

**Requirements:**
- Technology selection limited to commercially proven equipment with ≥5–10 operating references at comparable scale
- EPC contract (Engineering, Procurement and Construction) with a creditworthy contractor who provides:
  - Performance guarantees (minimum output at agreed efficiency)
  - Liquidated damages (LD) for completion delay and output shortfall
  - Defects liability period (typically 12–24 months post-commissioning)
  - Technology warranty back-to-back with OEM
- O&M agreement with an experienced operator (ideally the OEM or a certified operator)
- Independent Engineer (IE) appointed by lenders to review design and monitor construction

**Nigerian context:**
- Gas engines (Jenbacher, Caterpillar, MWM) are proven and have Nigeria/West Africa references — acceptable
- PSA and water scrubbing biomethane upgrading systems are commercially mature — acceptable
- High-rate AD systems (CSTR, plug flow, UASB for liquid) are commercially proven — acceptable
- Emerging technologies (pyrolysis, plasma gasification) are not acceptable for project finance in Nigeria at this stage
- Nigerian content requirements under NOGICD Act: plan for civil works and some fabrication to use local contractors; specify in EPC contract
- Equipment import logistics: factor 6–12 week lead time for major equipment into construction schedule

### Pillar 4 — Revenue Stack and Financial Returns

Projects must demonstrate that contracted revenues are sufficient to service debt with headroom, and that equity returns are attractive.

**Requirements:**
- Primary revenue: energy sales (PPA/gas sales) or gate fees — must cover full debt service at DSCR ≥ 1.3x without carbon revenue (or with carbon revenue haircut to 50%)
- Secondary revenue: carbon credits — additive to primary revenue; lenders apply 50% haircut or exclude from base case
- Tertiary revenue (where applicable): digestate sales, gate fees, heat — positive contribution but not load-bearing
- Base case DSCR ≥ 1.3x | Stress case DSCR ≥ 1.1x
- Equity IRR (levered): 15–25% (depending on project risk and equity type)
- Project IRR (unlevered): 10–15%

**Revenue stacking for Nigerian projects:**
The multi-stream revenue model (energy + gate fees + carbon) is the key to making projects bankable in a market where individual revenue streams carry risk:
- Gate fees (NGN) provide a volume-based floor — partially insulated from energy price risk
- Energy revenue (USD-indexed PPA) provides the primary debt service coverage
- Carbon credits (USD) add upside and serve as a partial FX hedge

Exception — P7 (Closed Landfill): Carbon credits are the primary revenue driver and must be structured as contracted forward sales to substitute for the revenue certainty that energy offtake provides for other projects.

### Pillar 5 — Permitting and Regulatory Readiness

Lenders will not reach financial close unless all material permits are in hand or their absence is specifically addressed and de-risked.

**Requirements:**
- Environmental Compliance Certificate from NESREA (EIA approval)
- State environmental permit (LASEPA, AEPB, or equivalent)
- NERC generation licence (provisional at minimum for financial close; full licence by COD)
- Land access agreement/lease with appropriate tenure (term ≥ loan tenor + 5 years minimum)
- Grid connection agreement (for grid-export projects)
- No material permit conditions that could affect operations or revenues
- Pioneer Status application filed (ideally approved before financial close)
- All community engagement requirements completed; no outstanding grievances

**Nigerian context — timeline:**
Allow 18–24 months from project initiation to full regulatory readiness. Start permitting in parallel with commercial negotiation — do not sequence them. The EIA process (12–18 months) is typically the critical path.

### Pillar 6 — Contract Architecture and Legal Structure

The project must be structured through a robust contractual web that allocates risk appropriately and gives lenders adequate protection.

**Required project contracts:**
1. Feedstock Supply Agreement (waste supply, gas rights, land access)
2. Offtake Agreement (PPA, gas sales, fuel supply)
3. EPC Contract
4. O&M Agreement
5. Land Lease or Site Access Agreement
6. Carbon Offtake Agreement (forward sale)
7. Insurance package (construction all-risk, third-party liability, business interruption)
8. Shareholder Agreement / JV Agreement (if applicable)
9. Financing Agreements (loan agreement, security documents, direct agreements)

**Legal structure:**
- Nigerian SPV (Special Purpose Vehicle) incorporated under CAMA (Companies and Allied Matters Act)
- SPV holds all project assets, contracts, and permits
- Sponsor guarantees during construction only (completion guarantee); limited recourse post-COD
- Security package: share pledge, asset charge, account pledge, assignment of contracts and insurance
- Governing law: Nigerian law for local contracts; English law for financing agreements (standard for DFI project finance in Nigeria)
- Dispute resolution: Nigerian courts for local matters; ICSID or London Court of International Arbitration (LCIA) for financing agreements

### Pillar 7 — Carbon Accounting and MRV

For projects that include carbon credits in the revenue model, the carbon framework must be robust enough to withstand lender scrutiny.

**Requirements:**
- Methodology selected and applicability confirmed before financial close
- PDD in preparation or substantially complete
- Validation by DOE engaged or completed
- Monitoring plan documented; monitoring equipment specified in EPC scope
- Carbon offtake agreement with creditworthy buyer for ≥ 30% of projected credit volume
- MRV budget included in project opex
- DNA no-objection letter or engagement letter obtained
- Additionality case documented

---

## 3. Risk Allocation Matrix

The following matrix summarises how key project risks are allocated across stakeholders in a bankable project structure.

| Risk | Allocated To | Mitigation Instrument |
|---|---|---|
| Feedstock volume shortfall | Feedstock supplier | Volume guarantee; liquidated damages in supply agreement |
| Feedstock quality deterioration | EPC contractor (equipment design tolerance); shared with supplier | Gas cleaning equipment specification; quality testing provisions |
| Construction delay | EPC contractor | Delay LDs; contractor performance bond |
| Construction cost overrun | Developer equity | Contingency reserve; EPC lump sum wrap |
| Technology underperformance | EPC contractor / OEM | Performance LDs; output warranty |
| Offtaker payment default | Offtaker | Payment security (escrow, guarantee); step-in right |
| Electricity price risk | Offtaker (if fixed PPA) | Fixed or floor price in PPA |
| NGN devaluation | Developer / shared | USD-indexed PPA; carbon USD revenue as hedge |
| Carbon price risk | Project (voluntary market) | Forward sale contract; diversified buyer base |
| Carbon methodology change | Project | Conservative baseline; PoA structure for resilience |
| Force majeure | Both parties / insurance | Business interruption insurance; FM provisions |
| Regulatory change | Shared / developer | Change in law provisions in contracts; regulatory engagement |
| Interest rate risk | Developer (if floating rate) | Interest rate swap (hedging) |
| Inflation risk | Shared | CPI escalation in PPA and supply agreements |
| Land tenure risk | Developer | Title due diligence; long-term registered lease |
| Community opposition | Developer | FPIC; community development agreement |
| Grid connection failure | DISCO / shared | Direct wire captive PPA preferred; grid backup provisions |
| Permitting delay | Developer | Early permitting start; experienced permit facilitator |

---

## 4. Bankability Assessment Framework — Scoring

Each project in this pipeline is assessed on the following scorecard. The bankability score guides prioritisation of development resources and identifies the key de-risking actions required before lender engagement.

| Dimension | Indicator | Score 1 (Low) | Score 2 (Medium) | Score 3 (High) |
|---|---|---|---|---|
| Feedstock | Supply agreement status | No agreement | MoU / heads of terms | Signed long-term agreement |
| Feedstock | Resource assessment | Preliminary estimate | Technical study complete | IE-reviewed and certified |
| Offtake | Agreement status | No agreement | Term sheet signed | Binding PPA/GSA executed |
| Offtake | Offtaker creditworthiness | State authority only | Local corporate | Multinational / investment grade |
| Technology | Maturity | Emerging / pilot | Commercial with limited refs | Proven with multiple refs |
| Technology | EPC status | Not appointed | Shortlist/MoU | EPC contract in place |
| Regulatory | Environmental permit | Not started | EIA submitted | EIA approved |
| Regulatory | Energy licence | Not started | Application filed | Licence in hand |
| Financial | DSCR base case | < 1.2x | 1.2–1.4x | ≥ 1.4x |
| Financial | Equity IRR | < 12% | 12–18% | ≥ 18% |
| Carbon | Framework | Not selected | Methodology selected | PDD submitted/validated |
| Carbon | Offtake | None | Indicative offer | Forward sale contracted |
| **Total (max 36)** | | | | |

**Score interpretation:**
- 30–36: Investment Ready — initiate lender formal due diligence
- 22–29: Near Bankable — 3–6 month sprint to address gaps; initiate lender pre-engagement
- 12–21: Development Stage — 12–24 months of development work required
- < 12: Concept Stage — significant work required before lender engagement

---

## 5. The Nigerian Bankability Equation

In Nigeria specifically, the bankability equation has several distinctive features that must be understood:

**Revenue currency mismatch:** Capex is USD; most operating revenues are NGN. The structural solution is:
1. USD-indexed PPA pricing (achievable with multinational offtakers)
2. USD carbon credit revenue (natural partial hedge)
3. InfraCredit NGN bond (if NGN revenues dominate — provides local currency debt at acceptable rates)
4. FX hedging instruments (limited availability in Nigeria; expensive)

**Lender pool is DFI-dominated:** Commercial Nigerian banks do not currently provide long-term project finance (10–15 year tenor) for waste-to-energy projects. The lending market for these projects is dominated by DFIs (IFC, AfDB, AFC, European bilaterals). DFI lending standards (IFC PS, environmental covenants, reporting requirements) apply.

**Political risk is real:** Project agreements with state governments and municipal authorities carry political risk — a change in government can affect the enforceability of concession agreements. Mitigation: long-term agreements with FGN-level guarantee or escrow backing; MIGA political risk insurance for foreign equity investors.

**Carbon revenue is secondary:** Nigerian waste methane projects are not viable as pure carbon plays (except P7). The primary revenue must be energy or gate fees. Carbon is the layer that improves equity IRR from marginal to compelling.

---

## 6. Lender Engagement Process

### Phase 1: Pre-Engagement (Development Stage)
- Share preliminary project information with 2–3 DFIs for indicative feedback
- Attend DFI deal origination events (AfDB Annual Meetings, IFC Africa Investor Forum)
- Engage DFI sector specialists (urban development, climate, infrastructure)
- Do not request formal term sheets until project is Near Bankable or Investment Ready

### Phase 2: Mandate (Near Bankable)
- Submit Information Memorandum (IM) with financial model, technical summary, contract status, and bankability scorecard
- DFI issues indicative term sheet
- Negotiate key terms (tenor, pricing, security, covenants, carbon revenue treatment)
- Appoint lender's IE and begin formal due diligence

### Phase 3: Due Diligence (Investment Ready → Financial Close)
- Lender's IE reviews technical feasibility, design, resource assessment
- Legal due diligence on all project contracts
- Environmental and social due diligence against IFC PS
- Financial model review and sensitivity testing by lender's team
- Credit committee approval
- Condition precedent satisfaction
- Financial close

---

*Document version 1.0 — March 2026*
*Next document: 01-03_carbon-methodology-selection-matrix.md*
