# Design decisions

One entry per decision: what we chose, why, and what it depends on. Newest first.

## 2026-12-22: Gate clamp and gate driver for the IPD90

**Chosen:**
- Gate Zener: Nexperia BZX84-B10 (or Diodes BZX84B10-7-F), 10 V ±2%, SOT-23. Cathode on the source, anode on the gate.
- 1 MΩ gate-source resistor in parallel with the Zener.
- 10 kΩ series resistor from the gate to the driver N-FET.
- Driver N-FET: Diodes DMN62D0U (60 V, on-resistance listed at 1.8 V gate drive).

**Why:**
- The IPD90 gate is rated −16 V, the same as the 16 V survive level. While the switch is on, a clamped spike (26 V) would land across the gate.
- ±2% keeps the worst-case Zener voltage at 10.3 V (hot), so the margin is 16 / 10.3 = 1.55×. A ±5% part would fall below 1.5× when hot.
- The Zener leaks 200 nA max at 7 V, and a full pack puts only 7.2 V across it, so it never steals gate drive. It has 0 V across it when the switch is off, so it adds nothing to off current.
- At an empty pack the gate still gets 4.95 V, above the 4.5 V the IPD90 is rated at.
- Zener current is 1.6 mA during a clamped spike (17 mW) and 0.6 mA at 16 V continuous, far under its 250 mW rating.
- Driver N-FET: the latch drives it from the 1.8 V rail, so it needs an on-resistance listed at 1.8 V. A 2N7002 was considered first but its threshold can be up to 2.5 V, so it may not turn on. The DMN62D0U's drain sees the 26 V clamp when off; 60 V gives 2.3× margin.

**Still to do:** read the DMN62D0U's IDSS from its datasheet into the off-current sheet; confirm DigiKey stock for both parts.

**Numbers:** `sprinklefusion/calculations/sprinklefusion_calculations.xlsx`, Gate drive sheet.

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
- Gate Zener: the gate is rated only −16 V, the same as the survive voltage, so the Zener is required (see the gate clamp entry above).

**Numbers:** `sprinklefusion/calculations/sprinklefusion_calculations.xlsx`, MOSFET and Protection sheets.
