# P3-02 — Technical Design and Equipment: LFG to Transport Fuel
*Last updated: March 2026 | Part of: 02-projects/P3-LFG-Transport*

---

## 1. Design Basis

**Configuration:** LFG extraction → pre-treatment → membrane upgrading → CNG compression → on-site dispensing + tube trailer loading
**LFG input:** 1,500 Nm³/hr
**RNG output:** 615 Nm³/hr at 96% CH₄
**CNG output:** 615 Nm³/hr × 24 hr × 0.44 kg/Nm³ = ~6,500 kg CH₄/day
**Design life:** 15 years
**Site:** Olusosun Landfill (or co-located with P1/P2)

P3 uses the same pre-treatment and upgrading train as P2 (scaled down for 1,500 Nm³/hr input). This document focuses on the **CNG dispensing station** design which is unique to P3.

---

## 2. Gas Extraction and Upgrading (P3 Subset)

P3 uses the same technology as P2-02, scaled for 1,500 Nm³/hr input:

| Equipment | P2 specification | P3 specification |
|---|---|---|
| H₂S removal | 2 × 3.0 m³ iron sponge | 2 × 2.0 m³ iron sponge |
| Refrigeration chiller | 40 kW cooling capacity | 30 kW cooling capacity |
| Siloxane activated carbon | 2 × 500 kg vessels | 2 × 350 kg vessels |
| Feed compressor | 132 kW (2,500 Nm³/hr) | 90 kW (1,875 Nm³/hr) |
| Membrane upgrading unit | 2-stage; 820 Nm³/hr output | 2-stage; 615 Nm³/hr output |
| Permeate flare | 3,000 Nm³/hr | 2,000 Nm³/hr |

**Equipment cost (upgrading train only, scaled from P2):** USD 2,500,000

---

## 3. CNG Compression and Storage

### 3.1 CNG Compression Package

After membrane outlet (615 Nm³/hr at 7–9 bar), CNG compression to 200 bar:

| Parameter | Specification |
|---|---|
| Inlet flow | 615 Nm³/hr |
| Inlet pressure | 7–9 bar (membrane outlet) |
| Outlet pressure | 200 bar (CNG standard) |
| Compressor type | 4-stage reciprocating; water-cooled interstage |
| Drive | 150 kW electric motor; IE3 efficiency |
| Configuration | 1 × duty + 1 × standby (N+1); CNG uninterrupted supply |
| Safety | Pressure relief on each stage; high-pressure trip; gas detection panel |
| Enclosure | Containerised; blast-proof panels; forced ventilation |
| Vendor | Fornovo Gas (Italy); PDC Machines (USA/Nigeria rep); or Kobelco via local agent |

**Daily CNG production:** 615 Nm³/hr × 24 hr = 14,760 Nm³/day = 6,500 kg CH₄/day (at 100% availability)
**At 85% availability:** ~5,525 kg CH₄/day average = 2,017 t CH₄/year

### 3.2 CNG Cascade Storage

Cascade storage buffers production from variable demand (fleet arrives for refuelling in peaks):

| Storage element | Specification |
|---|---|
| High pressure cascade | 3 banks × 12 × 50L cylinders at 250 bar = 1,800 L total |
| Effective storage | ~280 Nm³ CNG (at 200 bar; 1,800 L vessels) |
| Sufficient for | ~4 fast-fill vehicle operations × 70 Nm³/vehicle |
| Replenishment | Compressor continuously fills cascade between vehicles |
| Safety | All cascade banks ASME Section VIII pressure vessels; annual hydro test |

---

## 4. CNG Dispensing Station

### 4.1 Station Layout

The P3 CNG dispensing station is adjacent to the Olusosun site boundary (accessible from Airport Road or LAWMA access road):

**Station components:**
- Canopy structure (steel; 20 × 15m; two vehicle lanes)
- 3 × fast-fill CNG dispensers (Galileo, Liqtech, or ANGI)
- 1 × slow-fill bank (for overnight charging of light vehicles)
- Payment kiosk (Interswitch terminal; CNG prepaid card system)
- Station control room (fire suppression; SCADA; security camera)
- Flammable gas detection (LEL sensors; alarm + automatic shutoff)
- Emergency isolation valve (operated from control room + remote)
- Fencing and security booth (LAWMA-adjacent; secured access)

### 4.2 Fast-Fill Dispenser Specification

| Parameter | Specification |
|---|---|
| Type | Fast-fill CNG dispenser (NGV compliant; ISO 15500 series) |
| Fill pressure | 200 bar |
| Fill rate | 40–60 Nm³/minute per dispenser |
| Vehicle fill time (70 Nm³ tank) | ~1.5 minutes fast-fill |
| Dispenser accuracy | ±0.5% mass flow (MID approved for commercial billing) |
| Communication | Fuel management system (fleet card; Interswitch API) |
| Number of dispensers | 3 units (2-nozzle each; 6 nozzles total) |
| Throughput | ~60 vehicles/hour peak |

**Simultaneous vehicle capacity:** 6 vehicles (2 per dispenser × 3 dispensers)

### 4.3 Slow-Fill Station

For taxi and light vehicle fleets that can park overnight:

- 20 slow-fill outlets (wall-mounted; 2–5 Nm³/hour each)
- Vehicle parks at outlet; fills overnight (6–10 hours for full tank)
- Revenue: Prepaid card swipe at dispenser; auto-billing to fleet account
- Users: Lagos taxi operators; Uber/Bolt fleet owners who park at station

### 4.4 Tube Trailer Loading Bay (For Off-Site Delivery)

For fleet depots too distant for direct vehicle fill:
- 2 × tube trailer loading bays (simultaneous filling)
- Fill time: 90–120 minutes per trailer (3,600 Nm³ capacity)
- Daily capacity: 2 trailers/bay × 2 bays = 4 trailers/day = 14,400 Nm³/day
- Revenue: USD 0.28–0.32/Nm³ wholesale (lower than on-site retail)

**Note:** Tube trailer filling competes with on-site dispensing for compressor capacity. Priority protocol: On-site vehicle dispensing takes priority; trailers fill during off-peak hours (23:00–06:00).

---

## 5. Fleet Conversion Programme

### 5.1 Vehicle Conversion Kits

P3 project success depends on fleet conversion to CNG. Developer may support conversion by:

**Light vehicles (Toyota Hiace, Nissan Urvan — common Lagos minibus fleet):**
- Bi-fuel conversion kit (CNG + petrol; vehicle retains both tanks)
- Cost: NGN 250,000–350,000 per vehicle (Italian OMVL or BRC bi-fuel kit)
- Installation time: 1 day at certified installer
- Range on CNG: 200–300 km (full CNG tank)

**Bus (Iveco Daily, Zhongtong LNG-ready OEM — LAMATA fleet):**
- Dedicated CNG conversion or OEM CNG variant
- LAMATA's Zhongtong CNG buses: Already CNG-ready from factory
- No conversion needed — just supply CNG fuel

**HGV (Mack Trucks, Iveco Stralis NGV):**
- Dedicated CNG HGV: Available from CFAO Nigeria (Iveco franchise) or DT Dobie (Daimler Trucks)
- Price premium over diesel HGV: 15–25%
- Payback on fuel savings: 2–3 years at current diesel price

**Developer fleet conversion support:**
- Subsidised conversion programme: Developer offers NGN 100,000 conversion subsidy for first 500 vehicles that sign long-term fuel agreements
- Subsidy cost: NGN 50M total (USD 31,250 at NGN 1,600/USD) — included in CAPEX as customer acquisition cost

### 5.2 Volume Commitment Agreement (VCA)

Every fleet operator signing up for CNG supply executes a **VCA**:
- Term: 3–5 years (shorter than GSA; reflects fleet conversion uncertainty)
- Minimum volume: 80% of estimated daily consumption
- Price: Fixed in USD/kg (with NGN floor based on NGN/USD rate at signing)
- Price escalation: USD escalation 2%/year; NGN escalation: 5%/year (partial protection)
- Pre-payment: 1 month's fuel pre-payment deposited (security against late payment)
- Incentive: Discounted fuel rate for first 12 months (customer acquisition)

---

## 6. Station Safety and ATEX Classification

### 6.1 Hazardous Area Classification (ATEX/IECEx)

CNG station areas classified per IEC 60079-10:

| Zone | Area | Radius | Equipment requirement |
|---|---|---|---|
| Zone 0 | Inside compressor cylinders, piping | N/A | No ignition sources permitted |
| Zone 1 | Within 1.5m of dispenser nozzle; within 1m of vent | 1.5m | Certified EExd or EExi equipment only |
| Zone 2 | Within 4m of dispenser; within 3m of compressor vent | 4m | Certified EEx equipment; no open ignition sources |
| Non-hazardous | Beyond Zone 2; inside fire-rated control room | — | Standard equipment |

**All electrical equipment in Zone 1 and Zone 2: ATEX Zone 1 certified** (IEC Ex certification; Nigeria accepts IEC/ATEX certificates).

### 6.2 Fire and Gas Protection

- Gas detection: Catalytic bead LEL detectors at dispenser level + compressor room
- Alarm levels: 10% LEL = warning; 25% LEL = shutdown; 50% LEL = emergency isolation
- Fire suppression: CO₂ total flooding in compressor room; hand extinguishers at dispensers
- Emergency isolation valve: Motor-operated ball valve; closes on gas alarm; manual override
- CCTV: 8 camera coverage; connected to Lagos State CCTV network (community safety)

---

## 7. Equipment Cost Summary

| Equipment | Cost (USD) |
|---|---|
| Gas extraction + upgrading train (scaled from P2-02) | 2,500,000 |
| CNG compression package (dual; 615 Nm³/hr; 200 bar) | 450,000 |
| CNG cascade storage (3 banks) | 80,000 |
| Fast-fill dispensers (3 × dual-nozzle) | 180,000 |
| Slow-fill bank (20 outlets) | 40,000 |
| Tube trailer loading bay (2 bays) | 60,000 |
| Station canopy and civil works | 150,000 |
| ATEX electrical + gas detection + fire suppression | 120,000 |
| SCADA and station management system | 80,000 |
| Security booth + CCTV | 30,000 |
| Perimeter fencing + site preparation | 50,000 |
| Fleet conversion subsidy programme | 31,250 |
| **Total equipment + civil** | **3,771,250** |
| Development costs + permits + commissioning | 480,000 |
| Contingency (12%) | 452,550 |
| DSRA | 320,000 |
| **Total CAPEX** | **~5,024,000** |

Round figure: **USD 5.0M**

---

*Document version 1.0 — March 2026*
