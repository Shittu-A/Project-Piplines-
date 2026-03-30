# Implementation Plan — Nigeria Methane-to-Value Documentation Pipeline
*March 2026 | Scope: 7 Waste Sector Projects | Geography: Nigeria Only*

---

## Overview

This plan governs the writing of a complete documentation set covering 7 bankable methane-to-value projects in Nigeria. The documentation is structured in five waves following strict dependency order — context first, frameworks second, project deep-dives third.

**Total documents to write: 79** (excluding PROJECT_OVERVIEW.md and this file)

---

## Folder Structure

```
Project pipeline/
│
├── PROJECT_OVERVIEW.md                         ← master index (exists, update last)
├── IMPLEMENTATION_PLAN.md                      ← this file
│
├── 00-context/                                 ← Nigeria market & regulatory context
├── 01-framework/                               ← bankability, financial & carbon frameworks
├── 02-projects/                                ← 7 project deep-dives (8 docs each)
│   ├── P1-LFGE/
│   ├── P2-LFG-RNG/
│   ├── P3-LFG-Transport/
│   ├── P4-MSW-AD/
│   ├── P5-FoodWaste-AD/
│   ├── P6-WWTP-Biogas/
│   └── P7-ClosedLandfill/
├── 03-financial/                               ← financial model documentation
├── 04-carbon/                                  ← carbon market deep-dives
└── 05-appendices/                              ← glossary, directories, checklists
```

---

## Writing Waves

### Wave 1 — Foundations
*No upstream dependencies. Write these first — everything else references them.*

| File | Title | Notes |
|---|---|---|
| `00-context/00-01_nigeria-waste-sector-overview.md` | Nigeria Waste Sector Overview | MSW volumes, landfill inventory, LAWMA, OFMSW composition |
| `00-context/00-02_regulatory-and-permitting-framework.md` | Regulatory and Permitting Framework | NESREA, FMEnv, LASEPA, EIA process, permitting timeline |
| `00-context/00-03_energy-market-and-offtake-landscape.md` | Energy Market and Offtake Landscape | NERC, DISCOs, captive PPAs, MYTO, industrial offtake sectors |
| `00-context/00-04_gas-grid-and-biomethane-market.md` | Gas Grid and Biomethane Market | NGC/NNPC, industrial gas buyers, no biomethane standard yet |
| `00-context/00-05_carbon-markets-accessible-to-nigeria.md` | Carbon Markets Accessible to Nigeria | VCS, Gold Standard, Article 6 status, DNA, credit pricing |
| `00-context/00-06_development-finance-and-investor-landscape.md` | Development Finance and Investor Landscape | AfDB, IFC, AFC, InfraCredit, DFIs, climate PE funds |
| `05-appendices/05-01_glossary.md` | Glossary | Draft now, update throughout |
| `05-appendices/05-02_acronyms.md` | Acronyms | Draft now, update throughout |

---

### Wave 2 — Framework Documents
*Synthesise Wave 1 into structured tools. Depend on context docs.*

| File | Title | Depends On |
|---|---|---|
| `01-framework/01-01_bankability-framework.md` | Bankability Framework | 00-03, 00-06 |
| `01-framework/01-03_carbon-methodology-selection-matrix.md` | Carbon Methodology Selection Matrix | 00-05 |
| `01-framework/01-02_financial-model-architecture.md` | Financial Model Architecture | 01-01 |
| `01-framework/01-04_feedstock-contracting-guide.md` | Feedstock Contracting Guide | 00-01, 00-02 |
| `01-framework/01-05_offtake-structuring-guide.md` | Offtake Structuring Guide | 00-03, 00-04 |
| `03-financial/03-01_financial-model-master-guide.md` | Financial Model Master Guide | 01-02 |
| `03-financial/03-04_revenue-assumptions-nigeria-pricing.md` | Revenue Assumptions — Nigeria Pricing | 00-03, 00-04 |
| `04-carbon/04-01_carbon-market-strategy.md` | Carbon Market Strategy | 00-05, 01-03 |

---

### Wave 3 — Supporting Frameworks and Carbon Deep-Dives
*Depend on Wave 2. Can largely be written in parallel.*

| File | Title | Depends On |
|---|---|---|
| `01-framework/01-06_epc-and-om-contract-guide.md` | EPC and O&M Contract Guide | 01-01 |
| `01-framework/01-07_esia-and-permitting-checklist.md` | ESIA and Permitting Checklist | 00-02 |
| `03-financial/03-02_capex-benchmarks-by-project-type.md` | CAPEX Benchmarks by Project Type | 03-01 |
| `03-financial/03-03_opex-benchmarks-by-project-type.md` | OPEX Benchmarks by Project Type | 03-01 |
| `03-financial/03-05_carbon-revenue-modelling.md` | Carbon Revenue Modelling | 04-01, 03-04 |
| `03-financial/03-06_dscr-and-debt-sizing-methodology.md` | DSCR and Debt Sizing Methodology | 01-01, 01-02 |
| `03-financial/03-07_sensitivity-and-scenario-analysis.md` | Sensitivity and Scenario Analysis | 03-06 |
| `03-financial/03-08_sample-term-sheet-structure.md` | Sample Term Sheet Structure | 03-06, 01-01 |
| `04-carbon/04-02_verra-vcs-methodology-guide.md` | Verra VCS Methodology Guide | 01-03 |
| `04-carbon/04-03_gold-standard-methodology-guide.md` | Gold Standard Methodology Guide | 01-03 |
| `04-carbon/04-04_article6-and-itmo-pathway.md` | Article 6 and ITMO Pathway | 00-05 |
| `04-carbon/04-05_mrvprotocol-template.md` | MRV Protocol Template | 04-02, 04-03 |
| `04-carbon/04-06_carbon-offtake-and-forward-sale-guide.md` | Carbon Offtake and Forward Sale Guide | 04-01, 04-02 |
| `00-context/00-07_key-waste-sites-and-geospatial-inventory.md` | Key Waste Sites and Geospatial Inventory | 00-01 |
| `05-appendices/05-03_technology-supplier-directory.md` | Technology Supplier Directory | Wave 2 |
| `05-appendices/05-04_nigerian-government-contacts-and-agencies.md` | Nigerian Government Contacts | 00-02 |
| `05-appendices/05-05_reference-projects-global-comparables.md` | Reference Projects — Global Comparables | Independent |

---

### Wave 4 — Project Deep-Dives
*All 7 projects. Each has 8 documents. Write P1 first as the template-setter.*

**Document template per project (apply to all 7):**

| Slot | Document | Audience | Length |
|---|---|---|---|
| `Px-01` | Project Overview | Executive / Investor | 2,000–3,000 words |
| `Px-02` | Technical Design and Equipment | Engineer | 3,000–5,000 words |
| `Px-03` | Feedstock and Resource Assessment | Technical / Lender IE | 3,000–5,000 words |
| `Px-04` | Offtake and Revenue Structure | Commercial / Legal | 2,000–3,500 words |
| `Px-05` | Carbon Methodology and MRV | Carbon Practitioner / Lender | 2,500–4,000 words |
| `Px-06` | Financial Model Assumptions | Financial Modeller / Lender | 2,000–3,000 words + tables |
| `Px-07` | Regulatory and Permitting Pathway | Legal / Regulatory | 2,000–3,500 words |
| `Px-08` | Bankability Scorecard | Lender / Investor — executive | 800–1,200 words |

**Within each project folder, write in this order:** 01 → 03 → 02 → 05 → 04 → 07 → 06 → 08

**Project writing sequence:**

| Order | Project | Rationale |
|---|---|---|
| 1st | P1 — LFGE | Most mature tech globally; sets the template |
| 2nd | P4 — MSW-AD | Second most deployed; gate fee model is important |
| 3rd | P6 — WWTP Biogas | Retrofit model; distinct structure |
| 4th | P5 — Food Waste AD | Builds on P4; higher gate fees |
| 5th | P7 — Closed Landfill | Carbon-primary; unique structure |
| 6th | P2 — LFG to RNG | Grid injection challenges dominate |
| 7th | P3 — LFG Transport | Most nascent in Nigeria; depends on P2 tech |

---

### Wave 5 — Synthesis and Completion

| File | Title | Depends On |
|---|---|---|
| `05-appendices/05-06_due-diligence-document-checklist.md` | Due Diligence Document Checklist | All framework docs |
| `PROJECT_OVERVIEW.md` | Master Index (final revision) | All documents complete |

---

## Nigeria-Specific Positions — Consistent Across All Documents

These positions must be applied consistently throughout. Do not contradict them in individual documents.

### 1. DISCO Creditworthiness
DISCOs are financially distressed. **Industrial captive PPAs are the primary bankable offtake structure.** DISCO offtake is viable only with credit enhancement (escrow, partial risk guarantee, MIGA). Apply across: `00-03`, `01-05`, all `Px-04` documents.

### 2. No Biomethane Regulatory Framework
Nigeria has no biomethane grid injection standard as of 2026. **Bilateral industrial gas sales agreements are the near-term structure.** Grid injection is a medium-term aspiration requiring regulatory development. Apply across: `00-04`, `P2-07`, `P3-07`.

### 3. NGN Currency Risk
Capex is USD-denominated; most revenues are NGN. The NGN has undergone substantial devaluation. **Recommend USD-indexed offtake agreements where achievable; carbon credits in USD are a natural hedge.** FX risk management is a condition of financial close. Apply across: `01-02`, `03-04`, all `Px-06` documents.

### 4. Carbon Credits as Secondary Revenue (Except P7)
DFIs apply a haircut to carbon revenue in DSCR calculations (IFC: 50% discount; some DFIs: exclude from base case). **Carbon revenue is additive, not load-bearing, for projects P1–P6. For P7 (Closed Landfill), carbon is the primary bankability driver.** Apply across: `03-05`, `03-06`, all `Px-06` documents.

### 5. Article 6 Dependency Risk
Nigeria is in early Article 6 negotiations. Projects targeting financial close 2025–2027 **cannot rely on Article 6 authorisation.** Structure as VCS/GS voluntary market with Article 6 optionality. Apply across: `04-04`, all `Px-05` documents.

### 6. Pioneer Status
The Nigerian Industrial Development (Income Tax Relief) Act provides up to 5 years of income tax holiday for qualifying industries. **Pursue Pioneer Status as a standard project development step for all 7 projects.** Apply across: `00-02`, `03-04`, all `Px-06` documents.

---

## Document Quality Standards

- **Executive-facing docs** (Px-01, Px-08, 01-01): Investment memo style. No jargon without definition. Lead with the conclusion.
- **Technical docs** (Px-02, Px-03): Engineer-targeted. Process flows described in text. Specific equipment named. Nigerian conditions addressed explicitly.
- **Financial docs** (Px-06, 03-series): All figures in both NGN and USD with FX assumption stated. Base, upside, and downside case referenced for every key output.
- **Carbon docs** (Px-05, 04-series): Methodology IDs stated in full. Additionality test addressed explicitly. DNA engagement timeline noted.
- **All documents**: Nigeria-specific content is the primary focus. Do not default to generic emerging markets language — name specific agencies, specific sites, specific counterparties where known.

---

## Document Count Summary

| Folder | Documents |
|---|---|
| 00-context | 7 |
| 01-framework | 7 |
| 02-projects (7 × 8) | 56 |
| 03-financial | 8 |
| 04-carbon | 6 |
| 05-appendices | 6 |
| **Total** | **79** |

---

*Implementation Plan version 1.0 — March 2026*
