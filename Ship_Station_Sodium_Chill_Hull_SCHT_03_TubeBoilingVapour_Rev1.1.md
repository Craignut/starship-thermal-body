# Ship Station — Sodium Chill Hull: tube boiling and vapour transport

**CONCEPT — not SpaceX hardware**

No item in this design is locked without Craig Hoenderop's explicit sign-off.

Ship Station — Sodium Chill Hull · Study 3 of 6 · Independent engineering write-up · December 2026


**Study Rev 1.1** · Based on Master Record Rev 2.22 · 26 December 2026

Revision history: Rev 1.0 (8 Dec 2026): first public release. Rev 1.1 (26 Dec 2026): superseded banner and CONCEPT line added; the study count corrected from five to six; the broken pressure unit restored to "kPa"; Kutateladze wetted-arc lower bound stated as FAIL (0.91, 0.98 and 0.83) beside the Noyes–Lurie PASS; old 0.474 sonic constant named against the exact monatomic 0.726; 15 Dec 2026 two-node result cross-referenced; label column added to results tables; the visual-credit byline removed; SpaceX restored in the affiliation line.

**Craig Hoenderop** · Independent concept. Not affiliated with SpaceX.

> **SUPERSEDED.** The Ship Station Active Cooling paper states: "The Sodium Chill Hull is superseded." This study is kept as the historical Sodium Chill Hull record.

SUMMARY

- **Wall boiling (CHF).** The sodium on the inside wall of the windward tubes does not hit a boiling limit, even at the forward-edge hotspot with +50%. Against the measured Noyes–Lurie sodium pool-boiling burnout, the margin is ≥ 1.7 at its lowest point (wetted-arc case) and ≥ 2.7 at peak net flux (wetted-arc case; ≥ 8.8 on the fully flooded wall) (PUBLISHED data, DERIVED scaling). PASS on Noyes–Lurie. The Kutateladze lower bound on the wetted arc is a separate criterion and FAILS: 0.91 (hotspot ×1.5, INC), 0.98 (centreline hotspot 1.19×, PHYS) and 0.83 (hotspot ×1.5, PHYS) (DERIVED; logged as FAIL in Master Record Rev 2.25).
- **Bumping risk.** At low pressure (1–19 kPa) sodium can boil late and in bursts. The room to the 870 °C limit is 21–220 K, against PUBLISHED sodium superheats up to about 311 K. OPEN: needs a sodium coupon test.
- **Vapour transport.** Each hoop tube is its own vapour path. Fix (a), baseline of this study set: vapour leaves both ends of every hoop and the door stubs are fed, on the existing 8.6 mm bore, 0 t (DERIVED).
- **Viscosity.** Sodium vapour viscosity sourced at 1.95 × 10⁻⁵ Pa·s (PUBLISHED, Golden & Tokar ANL-7323). With it, the bank runs 816–837 °C at 1.33× (21.2 MW), 8–29 K under the 845 °C working limit (DERIVED).
- **Reserve.** An 8.7 mm bore (+0.13 t, DERIVED) is held in reserve; it would only be needed near twice the sourced viscosity, which no published value supports.

## 1. Heat path and tube geometry

The plasma heats the outer tube and web face. The 10 mm board sits behind the bank on the hull side, so it is not in the heat path into the tubes. Applied flux = gross − 0.85 σ (T\_w⁴ − 250⁴), from the coupled run. The tubes are treated as an unwicked sodium pool: 10 mm OD × 0.7 mm wall 316H at 20 mm pitch, 8.6 mm ID, flow area 58.1 mm², 938 tubes (windward = leeward spec, ASSUMED). Sodium inventory 0.387 kg/m² of bank (DERIVED); wetted-arc fraction 0.32 (DERIVED).

## 2. Tube wall boiling check (record Rev 2.21)

Limit: Noyes & Lurie measured sodium pool-boiling burnout, 400–1,000 × 10³ Btu/h·ft² at 1–8 psia, about √P (PUBLISHED, OSTI 4654349), extrapolated below 6.9 kPa. Lower bound: the Kutateladze 0.16 term.

| Case (INC unless stated) | Gross outer peak | Net outer peak | Noyes–Lurie margin, minimum (wetted arc) | Noyes–Lurie margin at peak net flux (wetted arc / flooded) | Kutateladze lower bound, minimum (wetted arc) | Label |
| --- | --- | --- | --- | --- | --- | --- |
| A: area-weighted 70° laminar 0.62× | 73 kW/m² | 41 kW/m² | 5.33 | 9.83 / 31.5 | 2.60 (PASS) | DERIVED |
| B: centreline hotspot 1.19× | 141 kW/m² | 107 kW/m² | 2.18 | 3.77 / 12.1 | 1.07 (PASS) | DERIVED |
| C: hotspot ×1.5 (212 kW/m²) | 212 kW/m² | 157 kW/m² | 1.86 | 5.71 / 18.1 | 0.91 (below 1 at window edge): FAIL | DERIVED |
| B, PHYS mode: centreline hotspot 1.19× | 141 kW/m² | 111 kW/m² | 2.00 | 2.73 / 8.78 | 0.98 (below 1 at window edge): FAIL | DERIVED |
| C, PHYS mode | 212 kW/m² | 165 kW/m² | 1.71 | 4.57 / 14.5 | 0.83 (below 1 at window edge): FAIL | DERIVED |

Source: tubeboil\_out.txt (DERIVED). Peak net flux into the sodium is 107–165 kW/m² at the hotspot cases, because the hot wall re-radiates part of the gross load. The Noyes–Lurie margin stays at or above 1.7 in every case, so the check is PASS on wall CHF by Noyes–Lurie. The Kutateladze lower bound on the wetted arc is FAIL: 0.91 (hotspot ×1.5, INC), 0.98 (centreline hotspot 1.19×, PHYS) and 0.83 (hotspot ×1.5, PHYS), all at the low-pressure edge of the window (bank 530–531 °C, saturation pressure about 1.0 kPa) (DERIVED). The 0.83 and 0.98 figures are different cases, not a conflict: 0.98 is the PHYS centreline hotspot, which Study Rev 1.0 did not list, and 0.83 is the PHYS ×1.5 hotspot. Master Record Rev 2.25 logs the FAIL at 0.91 / 0.98. Noyes–Lurie is measured sodium burnout data, but these minima sit below its 6.9 kPa data range, and neither criterion is validated at about 1 kPa, so the Kutateladze FAIL stands as flagged until tested.

## 3. Low-pressure bumping / incipient-boiling superheat

At 1–19 kPa the tube is in the published low-pressure sodium regime where boiling starts late and in bursts ("bumping"). When boiling finally starts the wall can overheat. Published sodium incipient superheats up to about 311 K are reported by others (Marto & Rohsenow, ASME J. Heat Transfer 88, 1966; Holtz & Singer, ANL-7383, PUBLISHED). The available excursion budget from the tube wall to the 870 °C limit is 21 K (case C, INC) to 220 K (case A, PHYS) (DERIVED). In the ×1.5 hotspot case that leaves only 21 K.

**Status: OPEN.** Only a small sodium coupon test can settle it. Roughening the inside of the windward tubes is a candidate mitigation and adds about 0 kg; its benefit is UNKNOWN.

## 4. Vapour transport (record Rev 2.21)

Under the 6 Dec crossover routing the hoop tubes are their own crossovers, so each 8.6 mm bore is the vapour path. The two branch headers (Ø205–265 mm) feed only the F-a′ leeward flap zone, and the 180 door-zone stubs are fed from one end only. First-pass arithmetic: 938 × 58.1 mm² = 0.0545 m² of bore, which at 741 °C (23.6 kPa, Fink & Leibowitz fit, PUBLISHED correlation) carries about 4.0 MW of vapour at the sonic limit (old hp sonic constant 0.474; the exact monatomic sonic constant is 0.726, which the old constant understates by about 35%) against the record's 15.9 MW. The cross-check confirmed the shortfall for the recorded layout: bore capacity at 741 °C is 4.0 MW one-end / 8.1 MW two-end with hp.py, 6.2 / 12.4 MW isentropic, and 5.5 / 11.0 MW at the record's Mach 0.5 convention (DERIVED). So the isothermal 741 °C bank assumption breaks: the windward tubes must run hotter to push the load through.

| Fix | Hardware | Result at 1.33× (21.2 MW) | Status | Label |
| --- | --- | --- | --- | --- |
| (a) Two-end vapour exit on every hoop, door stubs fed | None; existing 8.6 mm ID; 0 t | Bank 816–837 °C with the sourced viscosity, including viscous vapour losses (10% pressure-drop allowance, ASSUMED) | **Current baseline** | DERIVED |
| (b) External flank crossover pipes on top of (a) | 4 pipes about Ø39 mm ID × 7.07 m, +0.09 t + 25 kg sodium (double-viscosity case only) | Not needed at the sourced viscosity | Rejected again: a protrusion into the flow at max Q | DERIVED |
| (c) Larger hoop bore on top of (a) | 8.7 mm ID (10.1 mm OD at 0.7 mm wall), +0.13 t; pitch, about 4,900 header welds, 1 mm web unchanged | Minimum ID for 21.2 MW at ≤ 845 °C: 7.5–8.3 mm at the sourced viscosity; 8.74 mm at double viscosity | Held in reserve, not needed | DERIVED |

## 5. Sodium vapour viscosity

| Source | μ\_v | Label |
| --- | --- | --- |
| Golden & Tokar, ANL-7323, Aug 1967, eq. 5.20, saturated fit of Stefanov et al. | 1.95 × 10⁻⁵ Pa·s at bank temperature | PUBLISHED. Caveat: read from indexed text because the PDF download was truncated. |
| JNC TN9400 2000-004 (SIMMER) fit to Vargaftik & Yargin 1985, dilute gas, 1,100 K | 1.73 × 10⁻⁵ Pa·s | PUBLISHED, cross-check |
| Earlier assumed value in the sizing | 1.8 × 10⁻⁵ Pa·s | ASSUMED |
| Double-viscosity bound tested as a safety margin | 3.6 × 10⁻⁵ Pa·s | ASSUMED; not supported by published data |

## 6. Bank temperature at 1.33× with fix (a), 8.6 mm bore, two-end

| Convention | Sourced 1.95 × 10⁻⁵, no viscous drop | Sourced 1.95 × 10⁻⁵, 10% viscous drop | Double viscosity 3.6 × 10⁻⁵, 10% drop | Label |
| --- | --- | --- | --- | --- |
| hp sonic | 837 °C (+8.4 K to 845 °C) | 837 °C (+8.4 K) | 837 °C (+8.4 K) | DERIVED |
| Record Mach 0.5 | 804 °C (+41.1 K) | 816 °C (+29.2 K) | 849 °C (−3.6 K, fails 25 K rule) | DERIVED |
| Isentropic | 792 °C (+53.0 K) | 816 °C (+29.2 K) | 849 °C (−3.6 K, fails 25 K rule) | DERIVED |

Source: kv\_rerun\_out.txt (DERIVED). The "hp sonic" rows use the old 0.474 sonic constant. The 15 Dec 2026 two-node windward-mass check, with the exact monatomic constant 0.726, is reported in Study 1 Rev 1.1, Section 5a: F-a′ 1.33× hottest tube 821.6 °C on 0.726, 825.1 °C on Mach 0.5 and 858.1 °C on 0.474 (DERIVED). With the sourced viscosity the bank is 816–837 °C at 1.33×, a margin of +8 to +29 K to the 845 °C working limit (870 °C less the 25 K rule). The tightest case is set by the sonic limit (hp convention), not by friction. At the unsupported double viscosity the bank would reach 849 °C and miss the 25 K rule by about 4 K; that is the only case the 8.7 mm reserve bore covers.

Bore capacity at 845 °C, two-end, pressure drop ≤ 10%: hp 22.9 MW, Mach 0.5 31.2 MW, isentropic 35.1 MW at the sourced viscosity; 19.8 MW at double viscosity (DERIVED). With the 8.7 mm reserve bore: hp 23.4 MW (sourced), 20.8 MW (double) (DERIVED).

## 7. Cost bottom line

COST BOTTOM LINE

Fix (a): 0 t, cost nil added (ASSUMED). Reserve 8.7 mm bore: +0.13 t (DERIVED), not priced (cost UNKNOWN). Flank crossovers (b): +0.09 t plus 25 kg sodium (DERIVED), rejected. Sodium boiling coupon test: not priced in the record (UNKNOWN).

## 8. Open questions

1. Low-pressure bumping / incipient-boiling superheat: sodium coupon test needed; benefit of inside-wall roughening (UNKNOWN).
2. Two-end vapour exit on every hoop, and feeding the 180 door stubs (DERIVED count) from both ends: to be confirmed on a routing drawing.
3. The 10% vapour pressure-drop allowance (ASSUMED).
4. Golden & Tokar viscosity read from indexed text; confirm against the full PDF.
5. Liquid return: addressed by the 20 external return lines (Study 4), subject to its open items (UNKNOWN).

## 9. Sources

- Master Record Rev 2.21, 8 Dec 2026.
- scht-fluxmap/: tubeboil.py, tubeboil\_out.txt, README.md.
- scht-vapour-check/: bc\_final.py; kv/kv\_rerun.py, kv/kv\_rerun\_out.txt.
- Noyes, R. C. & Lurie, H., sodium pool-boiling burnout (OSTI 4654349).
- Marto, P. J. & Rohsenow, W. M., ASME Journal of Heat Transfer 88 (1966); Holtz, R. E. & Singer, R. M., ANL-7383.
- Golden, G. H. & Tokar, J. V., ANL-7323, August 1967 (saturated sodium vapour viscosity, eq. 5.20, Stefanov et al.).
- JNC TN9400 2000-004, SIMMER property set (fit to Vargaftik & Yargin 1985).
- Fink, J. K. & Leibowitz, L., thermophysical properties of sodium (vapour pressure correlation).

Ship Station — Sodium Chill Hull Study 3: Tube boiling and vapour transport · Study Rev 1.1 · CONCEPT — not SpaceX hardware · Independent concept. Not affiliated with SpaceX.
