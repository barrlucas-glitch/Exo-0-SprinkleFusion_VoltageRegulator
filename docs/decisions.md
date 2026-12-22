# Design decisions

One entry per decision: what we chose, why, and what it depends on. Newest first.

## 2026-12-22: Sprinklefusion power MOSFET (proposed, needs review)

**Proposed:** Infineon IPD90P04P4L-04 (P-channel, 40 V, TO-252/DPAK), used twice: power switch and reverse-battery FET, with a 10 V gate Zener.

**Why:**
- Chosen battery is the Liperior 1450 mAh 2S LiFe: 5.0 V empty to 7.3 V full.
- On-resistance is guaranteed at 4.5 V gate drive (6.6 mΩ max), so the switch is fully on down to an empty pack.
- 40 V drain rating gives 2.5× margin over the 16 V survive level and 1.54× over the SMBJ16A's 26 V clamp, so it meets the 1.5× margin rule.
- Leaded DPAK package is easier to hand-solder than leadless PowerPAK parts.
- In stock at DigiKey (about 1,950 pcs, $3.44 each on 2026-12-22).

**Rejected:**
- Infineon BSC030P03NS3G: on-resistance only guaranteed at 6 V gate drive or more.
- Vishay Si7157DP: 20 V drain and ±12 V gate are too low for the 16 V / 24 V requirements.
- Vishay SiR4407DP: good fit on paper but not in stock anywhere.
- Diodes DMP4010SK3: 14 mΩ at 4.5 V runs too hot at 12 A.
- TI LM7480 + N-channel FETs: its 5 µA shutdown current breaks the 7 µA off-current limit (SF 2.5).

**Depends on:**
- SF 1.1 being revised from 3.0–12.6 V to 5.0–7.3 V (Greg and Edwin to approve).
- Gate Zener: the gate is rated only −16 V, the same as the survive voltage, so the Zener is required.
- Still to read from the datasheet: hot on-resistance (Fig. 8 p5) and the transient thermal graph for 20 A for 1 s (the SOA graph only goes to 1 ms).

**Numbers:** `sprinklefusion/calculations/sprinklefusion_calculations.xlsx`, MOSFET and Protection sheets.
