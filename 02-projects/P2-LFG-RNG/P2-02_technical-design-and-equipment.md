# P2-02 — Technical Design and Equipment: LFG to RNG
*Last updated: March 2026 | Part of: 02-projects/P2-LFG-RNG*

---

## 1. Design Basis

**Reference project:** Olusosun Landfill, Lagos — P2 RNG production as standalone asset or co-located with P1 LFGE
**Input LFG:** 2,000 Nm³/hr (subset of available 9,800 Nm³/hr P50 resource; leaves balance for P1 LFGE)
**Input CH₄ content:** 52% average; 48–55% range
**Output RNG:** ≥ 96% CH₄; ≤ 2% CO₂; ≤ 1% O₂; ≤ 4 ppm H₂S; ≤ 0.1% siloxane
**Output flow:** ~820 Nm³/hr (at 87% CH₄ recovery)
**Product form:** CNG at 200 bar (primary); or pipeline injection at 4 bar (secondary)
**Design life:** 20 years

---

## 2. Gas Extraction and Collection

P2 uses the same gas extraction well field and collection header system as P1 (see P1-02 for full specification). P2 draws 2,000 Nm³/hr from the same Olusosun well field, diverted at the blower station header manifold.

**P2-specific extraction requirements:**
- Higher gas quality requirement: P2 needs CH₄ > 48% to achieve output purity ≥ 96% CH₄ after upgrading
- Lower O₂ tolerance: O₂ > 1% at upgrading unit inlet causes membrane degradation → P2 requires tighter O₂ control than P1
- Dedicated blower for P2 extraction zone: Avoids interference with P1 vacuum management

**P2 dedicated blower:**
- Capacity: 2,500 Nm³/hr (125% of design LFG throughput)
- Drive: 15 kW VFD-controlled electric motor
- Inlet: Manifolded from P2-dedicated well zone (high CH₄ wells; Section 4 and 5 of Olusosun)

---

## 3. Pre-Treatment System

Pre-treatment is the most critical design element for P2 — membrane and PSA systems are highly sensitive to contaminants. A three-stage pre-treatment train is required.

### 3.1 Stage 1 — H₂S Removal

**Target: < 4 ppm H₂S at upgrading unit inlet** (membrane and PSA rated for ≤ 10 ppm; 4 ppm target provides operating buffer)

**Design:**
- Lead-lag iron sponge vessels (2 × 3.0 m³ each; stainless steel 316L)
- Operating temperature: 35–50°C (use CHP waste heat from P1 to heat gas to optimal range)
- Media: SulfaTreat XT or THIOPAQ iron-impregnated wood chips
- Lead vessel: Duty; Lag vessel: Standby/polishing
- Media life: 8–12 weeks at 500 ppm H₂S inlet
- Activated carbon polishing vessel (200 kg) after iron sponge: Ensures < 4 ppm at membrane inlet

**Continuous H₂S monitoring:**
- Inlet to iron sponge: 0–1,000 ppm range
- Outlet of activated carbon (pre-membrane): 0–20 ppm range
- Alarm at 8 ppm; trip (divert to flare) at 12 ppm

### 3.2 Stage 2 — Moisture Removal

**Target: Dew point ≤ −20°C at upgrading inlet** (membrane requires dry gas to prevent water droplet fouling)

**Design:**
- Primary: Condensate knockout drum (stainless steel; auto-drain)
- Secondary: **Refrigeration chiller** (required for P2 — not optional as in P7)
  - Refrigerant: R134a
  - Cooling capacity: 40 kW (sized for 2,000 Nm³/hr at 35°C inlet)
  - Outlet dew point: −25°C (design; −20°C minimum operating)
  - Vendor: Atlas Copco FD refrigerated dryer series or equivalent
- Tertiary: Mole sieve adsorber guard (1 × 200 L vessel; automatic regeneration cycle every 8 hours)

### 3.3 Stage 3 — Siloxane Removal

**Target: < 0.1 mg/Nm³ siloxane at upgrading inlet** (siloxane is the most damaging contaminant for membranes — irreversible fouling)

**Design:**
- Activated carbon bed: 2 × 500 kg vessels (lead-lag configuration)
- Activated carbon type: Coal-based; 1,000–1,200 m²/g BET surface area; pH 7–8
- Media life: 3–6 months (Olusosun has active waste; siloxane loads up to 15 mg/Nm³)
- Replacement: Vacuum tanker off-site disposal (contaminated carbon); Lagos licensed waste disposal
- Monitoring: Quarterly GC analysis of siloxane at vessel outlet; continuous gravimetric sensor optional

**Cost note:** Activated carbon media is the highest OPEX item in P2 pre-treatment. Media costs USD 4,000–6,000/replacement × 3 replacements/year = USD 12,000–18,000/year per vessel.

### 3.4 Optional: Oxygen Removal (If O₂ > 1% at inlet)

If Olusosun gas O₂ > 1% (possible in perimeter wells near informal settlement encroachment):
- **AMETEK deoxygenation catalyst bed** (catalytic combustion of O₂ with trace CH₄): Reduces O₂ to < 0.1%
- Cost: USD 40,000–60,000 installed
- Trigger: Include if commissioning gas analysis shows O₂ > 0.8% regularly

---

## 4. Gas Upgrading Unit — Membrane System

### 4.1 Technology Selection

**Selected technology: Hollow-fibre membrane separation (Air Products PRISM or Generon/Parker)**

| Feature | Specification |
|---|---|
| Type | Two-stage hollow-fibre membrane (Stage 1: bulk CO₂ removal; Stage 2: polishing) |
| Input flow | 2,000 Nm³/hr LFG (at 52% CH₄) |
| Input pressure | 8–10 bar (feed compression required) |
| Output flow | ~820 Nm³/hr product gas (at 96% CH₄) |
| CH₄ recovery | 85–88% |
| Output pressure | 7–9 bar (available for further compression to CNG or pipeline) |
| Permeate (off-gas) | ~1,180 Nm³/hr at 15–20% CH₄; sent to flare for destruction |
| CO₂ in off-gas | 80–85% CO₂ (high purity; Phase 2 CO₂ capture option) |
| Module type | Spiral wound or hollow fibre; replaceable modules |
| Module life | 5–7 years (dependent on pre-treatment quality) |
| Footprint | 40-ft HC container (2 containers for full 2-stage system) |
| Installation | Factory-assembled; containerised; crane-lifted to pad |

**Two-stage configuration:**
- Stage 1 membrane: Removes ~85% of CO₂ in a single pass
- Stage 2 membrane (polishing): Reduces CO₂ from ~10% to < 2% in product
- Permeate from Stage 2 recycled to Stage 1 inlet (methane recovery improvement)

### 4.2 Feed Compression

Membrane requires 8–10 bar feed pressure. LFG from extraction system arrives at 0.1–0.3 bar above atmospheric.

**Feed compressor specification:**

| Parameter | Specification |
|---|---|
| Type | Reciprocating or screw compressor |
| Capacity | 2,500 Nm³/hr (125% design flow) |
| Inlet pressure | 0.1–0.5 bar gauge |
| Outlet pressure | 9.5 bar gauge |
| Drive motor | 132 kW; IE3 efficiency |
| Configuration | 2 × 66 kW stages (intercooled); or 1 × 132 kW single stage |
| Cooling | Air-cooled intercooler and aftercooler |
| Vendor | Atlas Copco GX132 or Ingersoll Rand SSR |

**Power consumption:** ~65–75 kW actual power at design conditions. Sourced from P1 LFGE engines (internal supply from project's own generation — reduces OPEX).

### 4.3 Permeate Handling

The membrane permeate stream (~1,180 Nm³/hr; 15–20% CH₄; 75–80% CO₂) is a CH₄-containing waste gas:
- Must be destroyed to earn carbon credits (cannot vent to atmosphere)
- Route to enclosed flare (P1 flare backup capacity used, or P2 dedicated flare)
- Carbon credits ARE earned on the CH₄ in the permeate stream (captured and destroyed)
- CO₂ in permeate: biogenic; IPCC zero-rated; vented via flare stack (CO₂ captured in Phase 2)

---

## 5. Product Compression — CNG Option

### 5.1 CNG Compression

For virtual pipeline delivery (tube trailer to LAMATA BRT depot):

| Parameter | Specification |
|---|---|
| Inlet pressure | 7–9 bar (membrane outlet) |
| Outlet pressure | 200–250 bar (CNG standard) |
| Flow | 820 Nm³/hr |
| Compression type | Multi-stage reciprocating (3–4 stage) |
| Drive | 200 kW electric motor |
| Cooling | Water-cooled interstage coolers |
| Vendor | Kobelco, Faber, or Greenfield Global CNG package |
| Safety | Pressure relief on each stage; automatic shutdown on overpressure |
| CNG storage buffer | 4 × tube trailers on-site (parking slots for loading and dispatch) |

**CNG tube trailer logistics:**
- Each trailer: ~3,600 Nm³ at 200 bar (30 × 50 L cylinder banks)
- Daily production: 820 Nm³/hr × 24 hr = 19,680 Nm³/day = ~5.5 trailer loads/day
- Fleet required: 6 trailers (3 in circulation; 2 in loading; 1 at depot)
- Trailer ownership: Leased from logistics company; included in OPEX

### 5.2 Pipeline Injection Option

If Ikeja gas ring main extension reaches within 2 km of Olusosun:
- Replace CNG compression with pipeline compression to 4–6 bar
- Inject into NNPC/NGC gas distribution system as RNG
- Revenue: NGC pays USD 0.22–0.28/Nm³ (wholesale grid price)
- This option lowers revenue but simplifies logistics (no trailer fleet)

**Current status:** Ikeja gas ring main extension is under study by NNPC Gas and Power. Timeline uncertain — not in base case.

---

## 6. Enclosed Flare (for Permeate and Bypass)

P2 requires a dedicated flare for:
- Membrane permeate (continuous; 1,180 Nm³/hr low-CH₄ gas)
- Upgrading unit bypass gas (when upgrading unit is offline for maintenance)
- Emergency gas dump from vessels

| Parameter | Specification |
|---|---|
| Flare capacity | 3,000 Nm³/hr LFG (to handle all LFG in bypass) |
| Combustion temperature | ≥ 850°C (AMS-III.G compliance) |
| Type | Enclosed ground flare (no visible flame) |
| Vendor | John Zink; Aereon; or Ceco Environmental (African representatives) |

**Alternative:** Use P1 LFGE project flare (if co-located) — add P2 permeate manifold tie-in.

---

## 7. Instrumentation and Control

**P2 SCADA requirements (additional to P1):**

| Instrument | Location | Purpose |
|---|---|---|
| Gas chromatograph (online) | Pre-treatment outlet | Continuous CH₄, CO₂, N₂, O₂ measurement |
| H₂S analyser (ppm range) | Pre-treatment inlet and outlet | Pre-treatment performance monitoring |
| Siloxane analyser or periodic sampling port | Post-activated carbon | Quarterly siloxane check |
| Dew point analyser | Pre-membrane | Moisture control |
| Flow meter (fiscal) | RNG product outlet | Revenue metering (ISO 17089 standard) |
| Pressure transmitters | Each stage | Safety and process control |
| Temperature transmitters | Compressor stages, coolers | |
| Gas detector (LEL) | Compressor room | Safety (explosive atmosphere detection) |
| CNG dispenser meter | Loading bay | Trailer filling quantity |

**SCADA integration:** P2 SCADA integrated with P1 SCADA (if co-located). Single SCADA room; P2 as additional module.

---

## 8. Equipment Cost Summary

| Equipment | Cost (USD) |
|---|---|
| Gas extraction + headers (P2 dedicated zone) | 180,000 |
| P2 blower (dedicated) | 40,000 |
| H₂S removal (iron sponge + activated carbon) | 85,000 |
| Refrigeration chiller + moisture removal | 120,000 |
| Siloxane removal (activated carbon × 2 vessels) | 80,000 |
| Feed compressor (2-stage; 132 kW) | 280,000 |
| Membrane upgrading unit (2-stage; 820 Nm³/hr RNG) | 1,400,000 |
| CNG compression package (820 Nm³/hr; 200 bar) | 850,000 |
| CNG storage / loading bay | 200,000 |
| Enclosed flare (3,000 Nm³/hr) | 180,000 |
| SCADA + instrumentation | 120,000 |
| Civil works (compound, pad, piping, electrical) | 250,000 |
| Containerised control room | 60,000 |
| **Total equipment + civil** | **3,845,000** |
| Development, commissioning, IE | 500,000 |
| Contingency (15%) | 577,000 |
| DSRA | 480,000 |
| **Total CAPEX** | **~5,400,000** |

*Note: Full CAPEX range per P2-01 overview: USD 8.5–11.5M reflects reference case with larger well field expansion. This USD 5.4M estimate is for 2,000 Nm³/hr input draw only (P2 standalone; wells shared with P1).*

---

*Document version 1.0 — March 2026*
