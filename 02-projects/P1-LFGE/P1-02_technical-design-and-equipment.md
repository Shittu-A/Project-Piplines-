# P1-02 — Technical Design and Equipment: LFGE
*Last updated: March 2026 | Part of: 02-projects/P1-LFGE*

---

## 1. Design Basis

All technical design parameters in this document are calibrated to the **5 MW reference project at Olusosun Landfill, Lagos**. Scale adjustments for smaller sites (Kano Wudil 1.5–3 MW; Ajakanga 1.5–2.5 MW) are noted where significant.

**Design life:** 20 years (financial model; gas engines replaced or overhauled at Year 10)
**Availability target:** 92% (8,067 hours/year operating)
**Fuel standard:** LFG with CH₄ content of 45–55%; after gas treatment

---

## 2. LFG Collection System

### 2.1 Vertical Extraction Wells

The well field is the primary LFG capture infrastructure. Wells create a negative pressure zone that draws gas from the waste body toward the header network.

**Well design (standard specification):**

| Parameter | Specification |
|---|---|
| Well depth | 70–80% of waste body depth (typically 15–25m at Olusosun) |
| Casing diameter | 200mm outer diameter |
| Casing material | HDPE SDR-11, perforated in lower 60% of screened zone |
| Perforations | 12mm slots at 50mm centres, 360° around circumference |
| Annular seal | Bentonite grout above perforated zone (top 30–40% of well depth) |
| Well cap | Stainless steel cap with flow control valve and sampling port |
| Condensate drain | 25mm HDPE condensate drain at well base |

**Well spacing and layout:**
- Initial well field: 45m triangular grid (conservative; allows expansion)
- Full-field density: 35–45m spacing for optimised collection
- Phase 1 (Year 1): 40 wells targeting highest-gas-yield zones (old, deep waste)
- Phase 2 (Year 2–3): Additional 25–35 wells as field expansion
- Total full-field well count: 65–75 wells

**Well installation:**
- Drill rig: Track-mounted cable percussion drill or rotary air drill
- Typical installation rate: 3–4 wells per day (200mm casing; 20m depth)
- Contractor: Nigerian oil-field drilling contractor with LFG well training
- Quality assurance: Each well pressure-tested and flow-tested before connection

### 2.2 Horizontal Header Network

**Pipe specification:**

| Parameter | Specification |
|---|---|
| Main header | 200mm HDPE SDR-11 |
| Sub-headers | 160mm and 110mm HDPE SDR-11 |
| Branch connections | 63mm HDPE per well connection |
| Fittings | Electrofusion HDPE fittings throughout |
| Slope | Minimum 1% fall toward condensate low points |

**Condensate collection:**
- Condensate pots at all header low points (automatic drain + manual isolation)
- Condensate pumped to designated sump; tested before disposal
- Condensate management critical — blockages reduce collection efficiency significantly

**Header route:**
- Buried: 600mm minimum cover (protection from site traffic)
- Surface-routed sections: galvanised steel secondary containment where traffic exposure
- Route mapped and GPS-referenced for maintenance

### 2.3 Gas Blower Station

**Blower configuration:**
- Duplex blower arrangement (2 × 100% capacity; N+1 redundancy)
- Duty/standby with automatic changeover on pressure or flow deviation

**Blower specification (5 MW project):**

| Parameter | Value |
|---|---|
| Design LFG flow rate | 3,200 Nm³/hour |
| Blower capacity (each) | 3,500 Nm³/hour (110% of design) |
| Suction pressure (well-side) | −5 to −20 cmH₂O (adjustable) |
| Discharge pressure | +25 to +40 cmH₂O (to gas treatment) |
| Drive | 22–30 kW electric motor; VFD-controlled |
| Material | Cast iron casing; stainless steel impeller |
| Seal type | Mechanical seal; oil-free design |

**Flare stack (enclosed ground flare):**
- Capacity: 3,500 Nm³/hour LFG (full blower output)
- Purpose: Safety destruction during start-up, maintenance, engine downtime
- Auto-ignition; flame monitoring
- Enclosed design (visible flame not required by LASEPA; reduces complaints)
- Located minimum 50m from blower station; prevailing wind considered

---

## 3. Gas Treatment System

### 3.1 Condensate and Moisture Removal

**Primary condensate knockout:**
- Vertical separator vessel; 316L stainless steel
- Operating pressure: atmospheric + blower discharge pressure
- Residence time: 5 minutes at design flow
- Level control with automatic drain pump

**Moisture removal (chiller/dryer):**
- Refrigeration-type chiller to dewpoint −5°C
- Capacity: Full design LFG flow rate
- Refrigerant: R404A or HFO equivalent (low-GWP)
- Condensate drain: automatic

### 3.2 H₂S Removal

**Technology selection:** Iron Sponge (for H₂S 100–400 ppm range)

At Olusosun, estimated inlet H₂S is 100–250 ppm. Iron sponge is most cost-effective for this range.

**Iron sponge specification:**

| Parameter | Value |
|---|---|
| Vessel type | Two lead-lag cylindrical vessels |
| Media | Iron oxide-impregnated wood chips (standard commercial product) |
| EBRT (Empty Bed Residence Time) | 60 seconds minimum |
| Media volume | 3–4 m³ per vessel (sized to 3-month media life) |
| Inlet H₂S | Up to 400 ppm (design) |
| Outlet H₂S | < 50 ppm (guaranteed) |
| Media regeneration | Controlled air purge (off-site incineration of spent media) |

**Alternative (if H₂S > 400 ppm at well test):** Activated carbon (impregnated) — higher OPEX but handles higher concentrations without vessel changeout frequency.

### 3.3 Siloxane Removal

**Technology:** Activated carbon polishing bed

Siloxanes deposit as silicon dioxide (white powder) on engine pistons and valves, causing catastrophic damage. All Olusosun gas must be treated — urban landfill with consumer electronics, silicone products.

| Parameter | Value |
|---|---|
| Design inlet siloxanes | Up to 20 mg Nm³ (Si basis) |
| Target outlet | < 3 mg/Nm³ Si (Jenbacher J420 requirement) |
| Carbon bed configuration | Two parallel vessels; alternating duty/regeneration |
| Activated carbon type | Impregnated granular activated carbon |
| Media change interval | 2,000–4,000 operating hours |

### 3.4 Final Gas Quality Monitor

Inline gas analyser before engine inlet:
- CH₄ concentration (%)
- CO₂ concentration (%)
- H₂S (ppm) — high-H₂S alarm trips gas to flare
- Oxygen (%) — high-O₂ alarm (indicates air ingress; potential explosive mixture)
- Dewpoint/moisture

Engine automatic shutdown on: H₂S > 100 ppm; O₂ > 2%; CH₄ < 35%.

---

## 4. Power Generation Equipment

### 4.1 Recommended Engine-Generator Sets

**Primary recommendation: INNIO Jenbacher J420 GS (via Clarke Energy Nigeria)**

Rationale:
- Specifically engineered for LFG and biogas fuel types
- Handles CH₄ variability (35–60% CH₄) better than diesel-converted engines
- Clarke Energy (Lagos, Victoria Island) provides in-country service, spare parts, and trained technicians
- IFC and AfDB project financiers recognise Jenbacher as approved supplier for LFG projects

**Engine specification (J420 GS):**

| Parameter | Value |
|---|---|
| Fuel | LFG (CH₄ 45–55%); modified for ≥ 35% CH₄ |
| Electrical output | 1,499 kW per unit (at ISO conditions) |
| Derating at 45°C ambient (Lagos) | ~5–7%; effective output 1,400–1,425 kW |
| Electrical efficiency | 40.1% (LHV basis) |
| Engine speed | 1,500 rpm (50 Hz) |
| Cooling | Jacket water cooling; heat recoverable |
| NOₓ emissions | < 250 mg/Nm³ (compliant with Nigerian EPA; low NOₓ version available) |
| Lubrication oil | Synthetic oil; extended drain interval for LFG service |
| Overhaul interval | 60,000 hours (full overhaul; major factory service) |
| Module footprint | 7.2m × 2.8m × 3.0m per unit |

**Configuration for 5 MW project: 4 × J420 GS units**

| Item | Value |
|---|---|
| Installed capacity | 4 × 1,425 kW (derated) = 5,700 kW |
| N-1 redundancy | With 3 engines running: 4,275 kW (85% of nameplate) |
| Firm capacity to PPA | 4,275 kW (N-1 basis; typical PPA capacity charge) |
| Nameplate for carbon MRV | 5,700 kW installed |

**Alternative: Caterpillar G3516 (via Mantrac Nigeria)**
- 1.6 MW per unit; well-proven in Nigeria oil sector
- Wider spare parts network locally
- Higher gas pre-treatment requirement (strict gas quality spec)
- Acceptable if Jenbacher lead time or pricing is unfavourable

### 4.2 Generator Set Enclosures

- Sound-attenuated containerised enclosures (acoustics: < 75 dB at 1m; LASEPA residential limit: 65 dB at site boundary — acoustic wall/berm required)
- Canopy: hot-dip galvanised steel; ventilation louvres; internal lighting
- Engine control panels: local display (kWh, kW, alarms) + Ethernet to site SCADA
- Fire suppression: CO₂ system per enclosure; FM200 alternative

### 4.3 Switchgear and Electrical Balance of Plant

| Component | Specification |
|---|---|
| Generator bus | 415V, 3-phase, 50Hz, earthed neutral |
| Step-up transformer | 415V / 11kV; 6.3 MVA; ONAN cooling; OLTC |
| 11kV switchgear | Vacuum circuit breakers; SCADA-integrated |
| Revenue metering | Class 0.5 CT/VT; NERC-compliant fiscal meter; MV sealed |
| Protection relays | Overcurrent, earth fault, differential, reverse power |
| Earthing | TT earthing system; earth resistance ≤ 1Ω |
| Harmonic filtering | Passive harmonic filters to IEEE 519 (for grid interface) |
| UPS | 30 kVA UPS for protection and SCADA; 4-hour autonomy |

**Point of delivery to captive offtaker:**
- 11kV ring main unit at offtaker's intake substation
- Direct buried 11kV cable (XLPE armoured); trench per Nigerian Distribution Code
- Metering at offtaker site (check meter) and at generator (fiscal meter)

---

## 5. Ancillary Systems

### 5.1 Site Control and SCADA

**System:** Siemens WinCC or ABB 800xA (OPC-UA standard protocol)
- Remote monitoring: plant manager and Clarke Energy service centre dashboard
- Data logging: 1-minute interval for all process parameters; 5-year retention
- Alarms: SMS + email to operations team; escalation to duty engineer
- Integration with carbon MRV data system (auto-export of hourly generation data)

### 5.2 Site Infrastructure

| Item | Specification |
|---|---|
| Site perimeter wall | 2.4m block wall + razor wire; LAWMA boundary |
| Site access | Security gate; vehicle log; biometric for key personnel |
| Control room | 6m × 4m containerised; air-conditioned; workstation + server rack |
| Maintenance workshop | 12m × 8m workshop; 5-tonne overhead crane; parts store |
| Diesel generator backup | 200 kVA diesel genset for site auxiliaries and control power during shut-downs |
| Water supply | Borehole + storage tank for cooling water top-up and welfare |
| Drainage | Oil/water separator at engine area; stormwater channels around site |

### 5.3 Fire and Safety Systems

- Gas detection: fixed CH₄ detectors at blower station, gas treatment, and engine room
- Fire detection: heat + smoke detectors in all enclosed areas
- Emergency stop: hardwired ESD pushbuttons (mushroom head) at all major units
- Emergency flare override: gas diverted to flare on any major plant trip
- Safety signage: bilingual (English + Yoruba at Olusosun)

---

## 6. Civil and Structural Design

### 6.1 Site Layout

```
[Landfill perimeter — LAWMA boundary]
[Well field header network — embedded]
     ↓
[Blower station + enclosed flare — upwind corner]
     ↓
[Gas treatment skid — elevated concrete pad]
     ↓
[Engine room (4 × J420 modules) — reinforced concrete pad]
     ↓
[Electrical room / MV switchgear — adjacent engine room]
     ↓
[Control room / office — at site entrance]
     ↓
[11kV cable route — direct buried to offtaker]
```

### 6.2 Foundation Design

- Engine pads: reinforced concrete; vibration isolation mounts (engine manufacturer spec)
- Blower station: concrete slab on grade; secondary containment for oil spillage
- Gas treatment: concrete slab with bund containment (secondary containment for condensate)
- Electrical room: elevated 300mm above site flood level (Lagos flood risk consideration)

### 6.3 Lagos-Specific Civil Considerations

- **Flood risk:** Site drainage design to Lagos State Flood Risk Management standards; engine room floor elevated
- **Soil bearing capacity:** Olusosun is built on compacted waste — deep piles (driven piles to virgin soil below waste) required for heavy foundations
- **Waste settlement:** Landfill waste continues to settle; gas header support design must accommodate 50–100mm differential settlement over project life
- **Access road:** Internal site road from LAWMA gate to engine room; reinforced granular base; 10-tonne axle load

---

## 7. Construction Phasing

| Phase | Activity | Duration |
|---|---|---|
| Site preparation | Clearing, access road, perimeter wall, drainage | 2 months |
| Civil works | Piles + foundations for engine pad, gas treatment, blower | 3 months |
| Well field Phase 1 | Drill 40 extraction wells; install headers to blower station | 3 months (concurrent) |
| Equipment erection | Gas treatment skid, blower station, enclosed flare | 2 months |
| Engine delivery + installation | J420 modules arrive (16–24 week lead time); erect on pads | 2 months |
| Electrical works | Switchgear, transformers, cable installation, metering | 2 months |
| Commissioning | Gas management commissioning; engine pre-commissioning | 1 month |
| Hot commissioning | Trial generation; PPA synchronisation; NERC inspection | 1 month |
| COD | Commercial Operations Declaration | Month 16–18 from EPC NTP |

---

## 8. Equipment Maintenance Programme

### 8.1 Preventive Maintenance Schedule

| Interval | Activity | Responsible |
|---|---|---|
| Daily | LFG flow check; engine oil level; blower inspection | Site operator |
| Weekly | Well-field valve optimisation; condensate drain check | Site technician |
| 250 hours | Engine oil and filter change; spark plug inspection | Clarke Energy |
| 1,000 hours | Air filter; cooling system check; gas analyser calibration | Clarke Energy |
| 4,000 hours | Minor engine overhaul; injectors; valve clearance | Clarke Energy |
| 15,000 hours | Intermediate overhaul (pistons, rings, bearings) | Clarke Energy + INNIO |
| 60,000 hours | Major overhaul (full engine rebuild) | INNIO-authorised workshop |

**Gas treatment maintenance:**
- Iron sponge media: Replace approximately every 3 months (or based on H₂S breakthrough monitoring)
- Activated carbon: Replace media every 2,000–4,000 hours; spent media sent off-site for regeneration or disposal

### 8.2 Spare Parts Strategy

**Critical spares held on-site (recommended first year):**
- 2 × complete spark plug sets (all cylinders)
- 1 × engine oil filter set (6-month supply)
- 1 × iron sponge media charge (one vessel refill)
- 1 × activated carbon charge (one vessel refill)
- 2 × condensate drain pump
- 1 × blower mechanical seal set
- Fuses and circuit breakers for switchgear

Clarke Energy Lagos parts warehouse holds fast-moving Jenbacher spares. Lead time for INNIO-specific parts from Austria: 4–8 weeks (sea freight) or 1–2 weeks (air freight for emergencies). Emergency air freight budget: USD 20,000/year included in OPEX.

---

*Document version 1.0 — March 2026*
