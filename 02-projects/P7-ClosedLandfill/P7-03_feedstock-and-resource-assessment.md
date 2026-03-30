# P7-03 — Feedstock and Resource Assessment: Closed Landfill
*Last updated: March 2026 | Part of: 02-projects/P7-ClosedLandfill*

---

## 1. Closed Landfill Gas Generation Dynamics

### 1.1 Gas Generation Profile Over Time

Unlike active landfills (P1) where gas generation is sustained by continuous waste addition, closed landfill gas generation follows a **declining curve** after closure:

```
Gas generation rate
        |
Peak    |              ← Active phase peak
        |        ___
        |      /     \
        |    /         \
        |   /           \___
        | /                  \___
        |/                        \___
        +-----|-----|----|-----|-------|--→ Time
           Closure   5yr  10yr  15yr   20yr
```

**Key parameter: k (first-order decay rate constant)**
- k determines how fast the gas resource declines post-closure
- Higher k = faster decomposition = gas peaks sooner but declines faster
- Nigerian closed landfills (warm, high-moisture): k = 0.10–0.15 year⁻¹ (relatively fast decay)
- At k=0.12: Gas generation reduces by ~12% per year after peak

**Implications for Solous sites:**
- Solous 1 (closed ~2000; 25 years old in 2025): Well past peak; in steady decline
- Solous 2 (closed ~2010; 15 years old in 2025): Approaching or just past peak
- Combined resource: Relatively stable in near term (Solous 2 offsets Solous 1 decline)
- Model shows total combined resource declining ~8% per year through project life

### 1.2 Gas Generation at Time of Project

**LandGEM declining gas model for Solous 1:**

Approximate calculation (update with actual site data):

```
Solous 1 parameters:
  WIP: 6 million tonnes
  Closure year: 2000
  k = 0.12 year⁻¹
  L₀ = 100 m³/tonne CH₄
  CH₄ fraction: 50%

Gas at Year 2026 (26 years post-closure):
  Q_CH₄ = Σ(k × L₀ × M_i/10 × e^(-k × t_i))
  Simplified: Use LandGEM tool directly

Approximate result: ~300–500 Nm³/hr CH₄ in 2026
Declining at ~10%/year by 2026
```

**LandGEM estimate for Solous 2:**
```
  WIP: 5 million tonnes
  Closure year: 2010
  Year 2026: 16 years post-closure

Approximate result: ~350–600 Nm³/hr CH₄ in 2026
Still near peak; declining at ~8%/year from 2026
```

**Combined Solous 1+2:**
```
Year 2026: 650–1,100 Nm³/hr CH₄
LFG at 50% CH₄: 1,300–2,200 Nm³/hr total LFG
Declining at ~9% combined per year from 2026
```

### 1.3 Projected Gas Resource Over Time

| Year | Combined CH₄ (Nm³/hr) | Collected (60% efficiency) | Electricity potential |
|---|---|---|---|
| 2026 (project start) | 875 (mid) | 525 | 0.9 MW |
| 2028 (COD) | 727 | 436 | 0.75 MW |
| 2030 | 604 | 362 | 0.62 MW |
| 2033 | 455 | 273 | 0.47 MW |
| 2036 | 343 | 206 | 0.35 MW |
| 2040 (project end) | 230 | 138 | 0.24 MW |

**Observations:**
1. The gas resource is smaller than estimated in P7-01 (which used optimistic 900–1,600 Nm³/hr for LFG at 50% CH₄)
2. Actual CH₄ available to engines declines from ~525 Nm³/hr at COD to ~138 Nm³/hr by 2040
3. Electricity generation is only viable in Years 1–8; after that, flare-primary
4. However, carbon credits continue throughout (flare destroys CH₄ regardless of engine use)

**Revised project configuration:** Given this resource profile, consider **flare-primary** (Option A) for the carbon credits, with a small engine (500 kW single J320) operating in Years 1–8 only.

---

## 2. Gas Quality Assessment

### 2.1 Closed Landfill Gas Quality

Gas quality at closed landfills differs from active landfills in several ways:

| Parameter | Active landfill (P1) | Closed landfill (P7) | Notes |
|---|---|---|---|
| CH₄ (%) | 45–55% | 40–52% | Declining CH₄ as old waste decomposes |
| CO₂ (%) | 38–48% | 40–50% | CO₂ fraction increases as CH₄ declines |
| N₂ (%) | 2–8% | 5–15% | Air ingress through aging cover |
| O₂ (%) | 0.5–2% | 1–5% | Higher O₂ = more air infiltration |
| H₂S (ppm) | 100–250 | 50–200 | Declining H₂S as sulfate-reducing bacteria slow |
| Siloxanes | 5–25 mg/Nm³ | 3–15 mg/Nm³ | Declining as consumer products decompose |

**Key risk: High O₂ content** at closed landfills. If O₂ > 3%, mixed with CH₄ creates explosive atmosphere risk and engine trip. Causes:
- Poor or degraded surface cover at Solous (informal settlement encroachment)
- Seasonal cracking of cover (dry season Harmattan)
- Subsidence creating pathways for air ingress

**Design response:** O₂ analyser at blower inlet; automatic flare diversion if O₂ > 2.5%; engine trip if O₂ > 1.5%.

---

## 3. Gas Well Testing Protocol (Closed Landfill)

### 3.1 Phase 1: Surface Emission Survey

Before drilling wells, map surface methane emissions at the closed site:
- Walk-over survey using portable FID (Flame Ionisation Detector) across entire site
- Map hot spots (high CH₄ emission zones) — these indicate underlying gas-rich areas
- Identify low-emission zones (good cover; gas already dissipated or waste fully stabilised)
- Duration: 2 days survey; output: Site heat-map of surface emissions

Cost: USD 5,000–8,000 (consultant + equipment rental)

**Note for Solous 1 and 2:** Informal settlements (shanty housing) have encroached on portions of the Solous buffer zone. These areas cannot be used for well installation. Map exclusion zones first.

### 3.2 Phase 2: Exploratory Well Drilling

Install 5–10 exploratory wells in high-emission zones identified in Phase 1:
- Well depth: 8–12m (Solous waste depth is generally less than active Olusosun)
- Install 100mm HDPE perforated casing
- Connect to portable vacuum pump + flow meter
- Measure: LFG flow, CH₄%, O₂%, H₂S, temperature
- Duration: 2 weeks/well; 4–6 wells simultaneously
- Cost: USD 30,000–50,000

### 3.3 Phase 3: Calibrated LandGEM Model

Use exploratory well data to calibrate LandGEM:
- Actual measured CH₄ flow → back-calculate effective k and L₀ for site
- This is more accurate than using published Nigerian defaults
- Independent engineer reviews calibrated model → P50/P90 resource certificate

**Key deliverable:** Independent engineer resource certificate stating:
- P50 annual gas volumes over project life (basis for base case ERPA)
- P90 annual gas volumes (basis for minimum contracted volume in ERPA)
- Carbon credit projection (VCS AMS-III.G basis)

---

## 4. Declining Resource — Financial Model Implications

### 4.1 Credit Volume Projection

The AMS-III.G credit calculation tracks actual CH₄ captured and destroyed:

| Year | CH₄ collected (Nm³/hr) | Annual CH₄ (Nm³) | Credits (tCO₂e) |
|---|---|---|---|
| 1 (COD) | 436 | 3,817,360 | 82,099 |
| 3 | 362 | 3,170,608 | 68,169 |
| 5 | 300 | 2,630,000 | 56,545 |
| 8 | 225 | 1,971,000 | 42,409 |
| 10 | 187 | 1,638,120 | 35,220 |
| 15 | 118 | 1,033,680 | 22,224 |

After buffer pool (10%):
- Year 1: ~73,889 tCO₂e tradeable
- Year 5: ~50,890 tCO₂e tradeable
- Year 10: ~31,698 tCO₂e tradeable

### 4.2 ERPA Volume Matching to Declining Resource

The ERPA must account for declining credit volume. Options:

**Option A: Fixed annual volume ERPA (declining delivery)**
- Contract: 30,000 tCO₂e/year in Years 1–5; 20,000 in Years 6–10; 12,000 in Years 11–15
- Buyer gets declining annual deliveries; price fixed
- Simple to administer; buyer knows exact delivery

**Option B: % of actual production**
- Contract: 50% of annual actual credits at USD 12/tCO₂e
- Buyer accepts volume uncertainty in exchange for no delivery shortfall risk
- Appropriate for buyers who can tolerate volume flexibility

**Option C: Front-loaded fixed quantity (high years only)**
- Contract: 50,000 tCO₂e/year for 6 years only
- Very high early deliveries; ERPA expires in Year 6
- Maximises price certainty in early high-production years

**Recommendation: Option C** — contract large fixed volume in peak years; move to spot market for declining years. This maximises DSCR in early years (when debt service is highest) and avoids being locked into low prices in later years when credit volumes have declined.

---

## 5. Site-Specific Data for Kano Old Dumpsite (Site C2)

| Parameter | Value | Notes |
|---|---|---|
| WIP | 2–4 Mt | Lower certainty |
| Current LFG generation | 200–500 Nm³/hr LFG (estimated) | Very low certainty; needs measurement |
| Project type | Flare-only | Insufficient gas for economic engine |
| Annual credits | 5,000–12,000 tCO₂e | |
| Best structure | CPA under Nigeria Closed Landfill PoA | Standalone economics insufficient |

Kano C2 should be enrolled as a **Programme of Activities (PoA)** CPA alongside Kano Wudil (P1) and Solous 1+2. The combined PoA credit volume is bankable for a single ERPA with a corporate buyer.

---

*Document version 1.0 — March 2026*
