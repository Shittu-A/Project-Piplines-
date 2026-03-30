# P2-05 — Carbon Methodology and MRV: LFG to RNG
*Last updated: March 2026 | Part of: 02-projects/P2-LFG-RNG*

---

## 1. Applicable Methodology

### 1.1 VCS ACM0001 — Primary

**ACM0001 — Consolidated methodology for landfill gas project activities** is the primary methodology for P2, applying to:
- Capture and destruction of methane from landfill gas
- Electricity generation from LFG
- **Utilisation of LFG as fuel (gas sold directly)**

P2 falls within ACM0001 scope because:
- Gas is extracted from an active landfill (Olusosun)
- Methane is captured and combusted (in the upgrading process for CO₂ separation; permeate flared; product gas burned by industrial consumer)
- All CH₄ captured is ultimately combusted — either in the upgrading process or downstream by the gas buyer

**ACM0001 applies regardless of end use** (electricity or gas to fuel) because the baseline is uncontrolled LFG venting — not what the gas is used for after capture.

### 1.2 Scope Boundary

**Important determination: Who claims the carbon credits?**

Under ACM0001 for P2 RNG:
- Developer captures LFG → upgrades to RNG → sells to NB Nigeria
- Developer earns carbon credits for: (a) CH₄ captured and combusted in upgrading process; (b) CH₄ in permeate stream combusted in flare
- Developer does NOT earn credits for: Downstream fossil fuel displacement by RNG at NB Nigeria (this would require a different methodology — avoided fossil fuel combustion — and creates double-counting risk)

**Conservative approach (recommended):**
- Claim credits ONLY for methane captured and destroyed (upstream; at the landfill)
- Do NOT claim downstream fossil fuel displacement credits
- This aligns with standard ACM0001 boundary and avoids complex buyer audit interactions

**Result:** P2 carbon credits = same calculation basis as P1 LFGE (ACM0001 methane destruction), with adjustment for:
- CH₄ recovery in upgrading (87% recovered; 13% lost to permeate → permeate flared → all CH₄ credited)
- Grid displacement credits: Nil (no electricity exported to grid; engine electricity generated internally)

---

## 2. Additionality

ACM0001 uses the **Combined tool to identify the baseline scenario and demonstrate additionality** (Tool 01 + Tool 21):

**Step 1 — Baseline identification:**
The most plausible baseline is uncontrolled LFG venting. Same as P1-05 (Olusosun site; same regulatory absence; same site history).

**Step 2 — Investment analysis (financial additionality):**
Without RNG revenue, project relies on:
- Carbon credits alone: Insufficient for P2 CAPEX at USD 5.4M
- With RNG revenue: Project achieves DSCR > 1.30x (P2-06 confirms)
- Therefore, financial return without the project activity (uncontrolled venting) is zero; with the project and RNG revenue + carbon credits, return is positive → financial additionality confirmed

**Step 3 — Common practice:**
No operating landfill gas upgrading to RNG project exists in Nigeria or West Africa. Closest comparator: Rwanda (Gisozi Landfill RNG pilot, 2021 — first Sub-Saharan Africa). Nigerian precedent = zero → common practice test passed.

---

## 3. Emission Reduction Calculation

### 3.1 Baseline Emissions

Same as P1-05:
```
BE = Q_CH₄_captured × ρ_CH₄ × (1 - OX) × GWP100_CH₄
```
Where:
- Q_CH₄_captured = volumetric CH₄ flow at upgrading unit inlet (measured)
- ρ_CH₄ = 0.000717 t/Nm³
- OX = oxidation factor = 0.10 (10% soil oxidation of surface emissions)
- GWP100_CH₄ = 30 (AR5; applied per VCS guidance)

**Year 1 baseline:**
```
Q_CH₄ inlet: 2,000 × 52% = 1,040 Nm³/hr
Annual: 1,040 × 8,760 × 85% = 7,738,800 Nm³/year
CH₄ mass: 7,738,800 × 0.000717 = 5,549 t CH₄
BE: 5,549 × (1−0.10) × 30 = 149,823 tCO₂e
```

### 3.2 Project Emissions

**PE₁ — CO₂ from biogenic combustion:**
- Combustion of landfill CH₄ releases CO₂ (biogenic origin → IPCC zero-rated for LULUCF)
- VCS treatment: Biogenic CO₂ = zero project emissions under ACM0001 convention
- Result: PE₁ = 0

**PE₂ — Electricity consumption by upgrading unit:**
- Feed compressor (132 kW) + refrigeration chiller (40 kW) + membrane unit parasitic (~15 kW) = ~187 kW
- If electricity sourced from grid: Emission factor applies
- If electricity from P1 LFGE (internal supply): P1 already claims grid displacement credits; P2 uses P1 output → no additional credit for P2; but no PE for P2 either (internal allocation)
- If electricity from diesel genset: CO₂ from diesel combustion = PE₂ = 187 kW × 8,760 hr × 85% × 0.0003 t/kWh (diesel EF) = 418 t CO₂/year → minor but non-zero

**Recommended:** Source upgrading unit electricity from P1 LFGE engines (internal metered supply). Avoids diesel PE and grid PE entirely.

**PE₃ — CH₄ slip from upgrading (unfired venting):**
- ACM0001 requires any CH₄ vented without combustion to be subtracted
- P2 design: All permeate is routed to enclosed flare → zero unfired CH₄ slip
- Monitoring requirement: Confirm flare is operational whenever upgrading unit is running

**Total project emissions: ~420 t CO₂e/year (diesel PE₂ if applicable; zero if using P1 electricity)**

### 3.3 Net Emission Reductions

```
ER_net = BE − PE − Leakage
       = 149,823 − 420 − 0 (no leakage outside project boundary)
       = 149,403 tCO₂e/year gross

Buffer pool (10% for VCS): 14,940 tCO₂e
Net tradeable credits: ~134,463 tCO₂e/year (Year 1)
```

**Declining schedule (consistent with P1-05 rate):**

| Year | Net tradeable credits |
|---|---|
| 1 | 134,463 tCO₂e |
| 3 | 118,000 tCO₂e |
| 5 | 103,000 tCO₂e |
| 8 | 82,000 tCO₂e |
| 10 | 67,000 tCO₂e |
| 15 | 42,000 tCO₂e |

---

## 4. MRV Plan

### 4.1 Monitoring Parameters

| Parameter | Monitoring method | Frequency | Equipment |
|---|---|---|---|
| LFG flow rate at blower outlet (Nm³/hr) | Thermal mass flow meter | Continuous | Endress+Hauser t-mass 65 |
| CH₄ concentration at upgrading inlet (%) | Online GC + IR analyser | Continuous | Vaisala GMM70 / SRI GC |
| O₂ concentration at upgrading inlet (%) | Electrochemical cell | Continuous | Crowcon Tetra3 |
| H₂S at upgrading inlet (ppm) | Electrochemical cell | Continuous | Crowcon |
| RNG output flow rate (Nm³/hr; fiscal) | Coriolis or ultrasonic fiscal meter | Continuous | Emerson Daniel Series 3 |
| RNG CH₄ content (%) | Online GC at product outlet | Continuous | SRI Instruments |
| Permeate flow to flare (Nm³/hr) | Inductive flow meter | Continuous | Endress+Hauser |
| Permeate CH₄ content (%) | IR analyser | Continuous | |
| Flare operating hours and temperature | Hour meter + thermocouple | Continuous | SCADA |
| Upgrading unit operating hours | Hour meter | Continuous | SCADA |
| Internal electricity meter (upgrading parasitic load) | Sub-meter (kWh) | 15-minute | Schneider sub-meter |

### 4.2 Key ACM0001 Data Requirement for P2

**ACM0001 requires demonstration that all captured CH₄ is combusted:**
- Product gas (RNG) must be confirmed combusted by buyer: Buyer's gas meter reading + combustion confirmation letter annually
- Permeate gas: Flare temperature log confirms combustion at ≥ 850°C
- Upgrading unit maintenance bypass: During maintenance, all LFG diverted to flare (not vented)
- Gas holder (if installed): Volume tracked; no unmetered CH₄ release

**Monitoring report must account for all CH₄ inputs and outputs:**
```
CH₄_in = CH₄ at upgrading inlet (measured)
CH₄_out = RNG delivered (measured at fiscal meter) + CH₄ in permeate (measured) + CH₄ slip (< 0.1% per design)
CH₄_in ≈ CH₄_out (mass balance check; < 2% discrepancy acceptable)
```

### 4.3 Annual MRV Budget

| Activity | Annual cost (USD) |
|---|---|
| VVB/DOE annual verification | 32,000 |
| Gas analyser calibration (GC, IR) | 18,000 |
| Flow meter calibration (fiscal RNG + LFG) | 12,000 |
| Siloxane sampling + GC-MS lab analysis (quarterly) | 8,000 |
| Annual monitoring report preparation | 12,000 |
| Carbon developer advisory retainer | 10,000 |
| Verra registry annual fee | 1,500 |
| **Total MRV budget** | **93,500** |

---

## 5. ERPA Structure for P2

### 5.1 Credit Volume and ERPA

P2 produces significantly higher annual credits than P7 (130,000+ vs. 64,000 tCO₂e):
- Volume qualifies for Tier 1 corporate buyer (> 50,000 tCO₂e/year threshold)
- Large volume enables better carbon pricing (USD 12.50–14/tCO₂e vs. USD 12 for smaller projects)

**ERPA recommendation:**
- Tranche A (contracted): 50% of annual credits = ~67,000 tCO₂e/year; USD 13/tCO₂e fixed
- Tranche B (spot): ~67,000 tCO₂e/year sold on Verra registry spot or via broker
- Total carbon revenue Year 1: 67,000 × USD 13 = USD 871,000 + 67,000 × USD 14 spot = USD 938,000 = **USD 1,809,000/year**

### 5.2 P2 Carbon + P1 Carbon PoA Integration

If P1 and P2 are co-located at Olusosun, consider registering under a single ACM0001 large-scale project:
- Single PDD covering both electricity generation (P1) and gas upgrading (P2)
- Combined credits: P1 (~38,200 tCO₂e) + P2 (~134,000 tCO₂e) = ~172,000 tCO₂e/year combined
- Combined ERPA at 172,000 tCO₂e/year: Large enough for sovereign fund or global energy company
- Combined ERPA target: Equinor ASA (Norway; significant Africa portfolio + carbon strategy); Shell Energy; TotalEnergies
- Price: USD 13.50–15/tCO₂e for a 172,000 tCO₂e/year 12-year ERPA — premium for scale

**If registered separately:** P1 and P2 have separate VCS project IDs; separate ERPAs. Avoids complexity but foregoes scale premium.

---

*Document version 1.0 — March 2026*
