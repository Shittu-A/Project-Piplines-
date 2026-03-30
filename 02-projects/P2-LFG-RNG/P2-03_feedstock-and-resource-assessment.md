# P2-03 — Feedstock and Resource Assessment: LFG to RNG
*Last updated: March 2026 | Part of: 02-projects/P2-LFG-RNG*

---

## 1. Resource Basis

P2 draws from the same LFG resource as P1 LFGE at Olusosun. The full feedstock and resource assessment methodology is documented in P1-03. This document focuses on P2-specific considerations:
- Gas quality requirements for upgrading
- Resource allocation between P1 and P2 on the same site
- Gas quality parameter sensitivity to upgrading performance

---

## 2. P2 LFG Resource Allocation

### 2.1 Olusosun Total Available Resource

From P1-03:
- **P50 available LFG:** 9,800 Nm³/hr gross (at 95% collection efficiency and full well field)
- **P90 available LFG:** 7,200 Nm³/hr
- **Collection efficiency:** 65% of generated gas; collected into header system
- **CH₄ average:** 52%

### 2.2 P1 and P2 Split

P1 LFGE uses the bulk of the gas resource for electricity generation. P2 is designed as a complementary asset drawing from the same resource:

**Scenario A: P2 Standalone (no P1 LFGE built)**
- All 9,800 Nm³/hr directed to P2 upgrading
- Max RNG output: 9,800 × 52% × 87% recovery / 0.96 CH₄ content × correction = ~4,630 Nm³/hr RNG
- Annual production: 4,630 × 8,760 × 85% = 34.4 MMm³/year
- Scale too large for current Nigerian RNG market absorption
- Requires phased development and multiple offtake arrangements

**Scenario B: P2 Co-located with P1 (preferred)**
- P1 LFGE: 7,800 Nm³/hr (supports 5 MW generation)
- P2 RNG: 2,000 Nm³/hr (dedicated subset of high-quality wells)
- Total: 9,800 Nm³/hr (matches P50 resource)
- Both projects share well field, blower manifold, and site infrastructure

**Reference case for this document: Scenario B — P2 draws 2,000 Nm³/hr from Olusosun P2 zone.**

### 2.3 Well Zone Allocation

For P2 to achieve high-quality gas input, wells must be selected based on gas quality:
- **Section 4 and Section 5 of Olusosun** (older waste; 10–15 years; peak CH₄ generation): CH₄ 54–56%; O₂ < 0.5%; H₂S 250–400 ppm
- These wells dedicated to P2 extraction zone (higher-quality gas)
- P1 wells: Sections 1–3 and 6 (newer waste; mixed CH₄ 48–52%)

**Well quality management:**
- Monitor CH₄ per well group monthly
- Transfer wells between P1 and P2 manifold as gas quality changes over time
- Manifold valve bank allows dynamic well zone reallocation

---

## 3. Gas Quality Requirements for Upgrading

### 3.1 Minimum Gas Quality at Upgrading Inlet

The membrane upgrading unit has strict inlet quality requirements:

| Parameter | Membrane inlet limit | Olusosun typical | Risk |
|---|---|---|---|
| CH₄ (%) | ≥ 48% | 52% average | Low; within spec |
| CO₂ (%) | ≤ 45% | 44% average | Low |
| O₂ (%) | ≤ 1.0% | 0.8–1.5% | Medium — some P2-zone wells exceed 1% |
| H₂S (ppm) | ≤ 4 ppm (at membrane) | 300–600 ppm raw | High risk — requires robust pre-treatment |
| Siloxanes (mg/Nm³) | ≤ 0.1 | 8–15 mg/Nm³ raw | High risk — activated carbon required |
| Temperature (°C) | 10–45°C | 25–35°C | Low |
| Moisture | Dew point ≤ −20°C | 100% RH at blower outlet | Requires refrigeration chiller |
| Particulates | < 5 μm | Variable | Filter coalescer required at inlet |

**High-risk parameters requiring specific pre-treatment:**
1. **H₂S** (300–600 ppm raw → 4 ppm target at membrane): Three-stage removal (P2-02 Section 3.1)
2. **Siloxanes** (8–15 mg/Nm³ raw → 0.1 mg/Nm³ target): Activated carbon beds with frequent media replacement
3. **O₂** (potentially > 1.0%): O₂ scavenger catalyst if wells deliver above 0.8% O₂

### 3.2 Gas Quality Sampling Protocol

**Phase 1 (Development): Gas quality survey (before P2 design finalised)**
- Sample all candidate P2 wells for: CH₄, CO₂, O₂, N₂, H₂S, siloxane composition (D3, D4, D5), BTEX, chlorinated compounds
- Duration: 4 weeks (wet season and dry season sampling — siloxane varies seasonally)
- Laboratory: Eurofins Nigeria (certified); samples shipped to Eurofins Johannesburg if necessary
- Output: Gas quality certificate confirming upgrading unit design parameters

**Phase 2 (Ongoing Operations): Continuous monitoring**
- Online GC at pre-treatment outlet: Continuous CH₄, CO₂, O₂, N₂ measurement
- H₂S: Electrochemical continuous at pre-treatment inlet and outlet
- Siloxane: Quarterly canister sampling + GC-MS analysis at accredited lab
- Annual comprehensive gas composition analysis: Full ASTM D1945 plus extended siloxane panel

---

## 4. LFG Resource Decline and P2 Implications

### 4.1 Gas Resource Projections (P2 Zone)

The Olusosun P2-dedicated zone (Section 4 and 5; older waste 10–15 years) has peak gas generation currently. LandGEM projections for this zone:

| Year | LFG available (P2 zone) | CH₄ % | P2 design flow | Excess/deficit |
|---|---|---|---|---|
| 2028 (COD) | 2,600 Nm³/hr | 54% | 2,000 Nm³/hr | +600 Nm³/hr surplus |
| 2032 | 2,100 Nm³/hr | 52% | 2,000 Nm³/hr | +100 Nm³/hr |
| 2035 | 1,700 Nm³/hr | 50% | 2,000 Nm³/hr | −300 Nm³/hr deficit |
| 2038 | 1,350 Nm³/hr | 48% | 1,500 Nm³/hr (reduced) | −150 Nm³/hr |
| 2042 | 1,000 Nm³/hr | 46% | 1,000 Nm³/hr (reduced) | Balanced |

**Implication:** By Year 7 (2035), P2 zone gas supply falls below 2,000 Nm³/hr design flow. Upgrading unit operates at reduced throughput.

**Financial model response:**
- P2 throughput modelled at 100% Years 1–6; 85% Year 7; 70% Year 8+
- Upgrading unit efficiency (CH₄ recovery) drops slightly at reduced throughput (85% → 83% recovery)
- RNG output declines: 820 Nm³/hr (Years 1–6) → 600 Nm³/hr (Year 8+)

### 4.2 Supplemental LFG from P1 Zone (Flexible Operation)

If P2 gas falls below design, supplemental LFG can be drawn from P1 zone:
- P1 zone gas (CH₄ 48–50%; slightly lower quality): Can be directed to P2 after pre-treatment
- Lower CH₄ in feed → slightly lower RNG output purity (may need membrane tuning)
- This flexibility protects P2 RNG revenue through resource decline period

---

## 5. Alternative Site: Abuja (Gosa Landfill)

If P2 is developed at the Abuja Gosa landfill (P1 alternative site):

| Parameter | Olusosun Lagos | Gosa Abuja |
|---|---|---|
| WIP | 38 Mt | 15 Mt |
| LFG available | 9,800 Nm³/hr P50 | 3,500 Nm³/hr estimated |
| P2 allocation | 2,000 Nm³/hr | 1,000 Nm³/hr |
| Gas offtake market | Lagos industrial (large) | Abuja commercial/CNG (smaller) |
| Gas distribution infra | Ikeja ring main (limited) | Very limited |
| CNG vehicle market | LAMATA BRT (large) | Abuja inter-city (smaller) |
| P2 viability | High | Moderate |

**P2 is most viable at Olusosun, Lagos** given the combination of gas resource scale and proximate gas demand.

---

*Document version 1.0 — March 2026*
