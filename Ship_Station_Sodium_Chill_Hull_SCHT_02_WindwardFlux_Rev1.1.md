# Ship Station — Sodium Chill Hull: windward flux map and engineering-method aeroheating check

**CONCEPT — not SpaceX hardware**

No item in this design is locked without Craig Hoenderop's explicit sign-off.

Ship Station — Sodium Chill Hull · Study 2 of 6 · Independent engineering write-up · December 2026


**Study Rev 1.1** · Based on Master Record Rev 2.22 · 26 December 2026

Revision history: Rev 1.0 (8 Dec 2026): first public release. Rev 1.1 (26 Dec 2026): superseded banner and CONCEPT line added; the study count corrected from five to six; label column added to the flux-map, aeroheating and thermal-result tables; record gross, gates and the 841.7 / 375.9 °C check labelled; the generic source phrase restored to NASA as the published source; the visual-credit byline removed; SpaceX restored in the affiliation line.

**Craig Hoenderop** · Independent concept. Not affiliated with SpaceX.

> **SUPERSEDED.** The Ship Station Active Cooling paper states: "The Sodium Chill Hull is superseded." This study is kept as the historical Sodium Chill Hull record.

SUMMARY

- **Question.** How much of the record's gross windward heating (119 kW/m² peak, 51.2 MJ/m², DERIVED, record) actually lands on the F-a′ windward bank footprint (z 18.4–37.1 m)?
- **Engineering-method aeroheating check (record Rev 2.21), current basis.** Area-weighted peak 0.48× (60° laminar) to 0.97× (70° turbulent bound with the +50% band) of the record gross (DERIVED, not CFD).
- **Earlier flux map (record Rev 2.20), superseded.** The Shuttle-calibrated map gave area-weighted peak 0.25 / 0.38 / 0.47× (low / central / high) (DERIVED). The Rev 2.21 check supersedes it because the constant-section barrel attachment line does not decay like the Shuttle centreline; it is kept below for reference only.
- **Result.** F-a′ passes every case. Least margin against the 870 °C limit is +96 K (INC, turbulent ×1.5, 134 °C start) (DERIVED).
- **Confirmation item.** CFD or wind-tunnel confirmation is the remaining item ($0.15–0.4M, ASSUMED).

## 1. Basis and conventions

- **Record gross.** The record's 42 MW / 15.91 MW load is net of windward re-radiation (DERIVED from sodium\_entry\_profile.py); the gross peak is 119 kW/m² and the integral 51.2 MJ/m² (DERIVED, record).
- **Footprint.** Bank footprint z 18.4–37.1 m, x/L 0.287–0.646 on an ASSUMED 52 m ship length, all on the clear barrel.
- **Start and board.** Start 121 °C or 134 °C, from the sun warm-up of the sodium on orbit (so the sodium is liquid and flowing before entry; 134 °C is above the 97.8 °C sodium melting point, PUBLISHED, Golden & Tokar, ANL-7323); 10 mm windward board in; polished leeward back; dull windward back; bank ε 0.85.
- **Limits.** Bank 870 °C with the 25 K rule (845 °C); leeward hull 425 °C with a 480 °C check (all ASSUMED design gates).
- **Modes.** INC is the upper-bound energy booking; PHYS is the energy-consistent booking (record convention).

## 2. Earlier windward flux map (record Rev 2.20, superseded by Rev 2.21)

Method: STS-5 windward-centreline peak heating (PUBLISHED, NASA CR-171665 / NTRS 19830024568, peaks read from plots ±5%), calibrated to Li et al., Acta Aerodynamica Sinica 40(5), 2022, Table 3 (PUBLISHED: Starship large-area 263 kW/m² and 51 MJ/m² versus Shuttle 290 kW/m²; ratio 0.907 DERIVED). Lateral decay across the windward half-cylinder is ASSUMED as cos^n (n = 1.5 / 1.25 / 1.0 for low / central / high; mean over centre 0.56 / 0.59 / 0.64). Li's wall condition was not confirmed; treated as cold-wall and applied ×0.96 for the bank (ASSUMED, 4–8%, inside the band).

| Route | Area-weighted peak | Area-weighted energy | Hotspot, footprint forward-end centreline (x/L 0.29) | Forward large-area max at x/L 0.10 (outside the bank) | Label |
| --- | --- | --- | --- | --- | --- |
| Low | 0.25× (30 kW/m²) (superseded; below the 0.48× engineering-method floor) | 0.19× (9.5 MJ/m²) | 0.65× (77 kW/m²) | 1.30× | DERIVED from PUBLISHED STS-5 peaks and ASSUMED lateral decay |
| Central | 0.38× (46 kW/m²) | 0.20× (10.2 MJ/m²) | 0.93× (110 kW/m²) | 1.85× | DERIVED from PUBLISHED STS-5 peaks and ASSUMED lateral decay |
| High | 0.47× (56 kW/m²) | 0.21× (10.9 MJ/m²) | 1.06× (126 kW/m²) | 2.12× | DERIVED from PUBLISHED STS-5 peaks and ASSUMED lateral decay |

All factors are against the record gross of 119 kW/m² and 51.2 MJ/m² (DERIVED). Condition 1 (area-weighted factor ≤ 1.0) is met on the map.

**F-a′ on the map:** every mapped case passes. Bank 440–622 °C, leeward hull 169–205 °C; least margin ≥ 248 K against 870 °C (INC, high route ×1.5 sharp pulse, 134 °C: bank 622 °C, hull 198 °C). Times above 649 / 538 °C are 0 / 0 to 0 / 3.8 min on the map (DERIVED, transient). The earlier 1.33× net-load check case remains 841.7 / 375.9 °C (INC, 134 °C), 28.3 K under 870 °C, PASS (DERIVED). The 15 Dec 2026 two-node windward-mass check, which gives the windward tubes their own thermal mass, is reported in Study 1 Rev 1.1, Section 5a: F-a′ 1.33× hottest tube 821.6–858.1 °C (DERIVED).

## 3. Engineering-method aeroheating check (record Rev 2.21)

This is an engineering method, not CFD. Geometry: 9 m cylinder (PUBLISHED). Angle of attack 70° (PUBLISHED, DLR HiSST-2022), with 60° as a PUBLISHED sensitivity (Li 2022; Kingdon 2025). Stagnation anchor: Sutton–Graves on the record 3-DOF trajectory, peak 237.3 kW/m² at 71.2 km, 7,224 m/s (DERIVED).

- **Lateral distribution.** Lees 1956 2-D Newtonian cylinder (PUBLISHED closed form) is close to, slightly slimmer than, cos^1.5 (lateral mean/centre 0.520 versus 0.556). The turbulent bound, local-pressure (p/p\_s)^0.8, gives 0.544 (DERIVED).
- **Along-body.** On a constant-section cylinder the laminar attachment line is uniform along the barrel (2-D crossflow), so the Shuttle centreline decay is not applied on the barrel (DERIVED reasoning). This is why the engineering method raises the area-weighted factor above the map's central 0.38×.
- **Transition.** The Poll attachment-line Reynolds number at the stagnation peak is 129 (freestream viscosity) or 556 (post-Newton, T\_e 2,000 K, ASSUMED) at 70°; criteria (PUBLISHED, Poll 1979; Pfenninger): R < 250 laminar even with trips, R about 600 natural transition. A tripped attachment line later in the pulse is not ruled out, and the tubes 0.11 m proud are large trips, so both laminar and turbulent-lateral bounds are carried.

| Case | Attachment-line / hotspot | Area-weighted peak | Area-weighted energy | Label |
| --- | --- | --- | --- | --- |
| 70° laminar (Lees) | 141 kW/m² (1.19× record 119) | 0.62× (73 kW/m²) | 0.62× (31.6 MJ/m²) | DERIVED |
| 70° turbulent bound (p^0.8) | 141 kW/m² (1.19×) | 0.65× (77 kW/m²) | 0.64× (33.0 MJ/m²) | DERIVED |
| 60° laminar (Lees) | 110.5 kW/m² (0.93×) | 0.48× (57 kW/m²) | 0.48× (24.7 MJ/m²) | DERIVED |
| 60° turbulent bound | 110.5 kW/m² (0.93×) | 0.50× (60 kW/m²) | 0.50× (25.8 MJ/m²) | DERIVED |
| 70° laminar + 50% band | — | 0.93× | — | DERIVED; +50% band ASSUMED |
| 70° turbulent + 50% band | — | 0.97× | — | DERIVED; +50% band ASSUMED |

All factors against the record gross 119 kW/m² (DERIVED). The top of the band, 0.97×, is still under the INC 1.25× break-even for the 25 K rule (Section 4).

## 4. F-a′ thermal results (coupled gross, record pulse, 134 °C start)

| Mode | Case | Bank peak | Margin to 870 °C | Leeward hull peak | Time above 649 / 538 °C | Label |
| --- | --- | --- | --- | --- | --- | --- |
| INC | 70° laminar, 0.62× | 662.6 °C | +207.4 K | 257.0 °C | 0.9 / 7.4 min | DERIVED |
| INC | 70° turbulent, 0.65× | 673.1 °C | +196.9 K | 261.9 °C | 1.2 / 7.9 min | DERIVED |
| INC | 70° laminar + 50%, 0.93× | 762.6 °C | +107.4 K | 309.7 °C | 4.6 / 9.8 min | DERIVED |
| INC | 70° turbulent + 50%, 0.97× | 774.4 °C | **+95.6 K** | 316.7 °C | 5.1 / 10.0 min | DERIVED |
| INC | 60° laminar / turbulent, 0.48× / 0.50× | 607.9 / 617.6 °C | +262.1 / +252.4 K | 233.5 / 237.4 °C | 0.0 / 4.2–4.7 min | DERIVED |
| PHYS | 70° laminar, 0.62× | 618.5 °C | +251.5 K | 237.2 °C | 0.0 / 4.4 min | DERIVED |
| PHYS | 70° turbulent + 50%, 0.97× | 721.8 °C | +148.2 K | 289.1 °C | 2.9 / 9.3 min | DERIVED |

Source: aeroheat\_out.txt (DERIVED). Every case passes the 870 °C, 25 K, hull 425 °C and hull 480 °C checks. The record rounds the least margin to +96 K. The transient exposure stays inside the design timeframe: at most 5.1 min above 649 °C and 10.0 min above 538 °C in these cases.

**Break-even uniform gross factor** on the record's 119 kW/m² (record pulse, 134 °C, coupled gross, DERIVED): INC 1.25× (25 K rule), 1.37× (870 °C), 1.65× (hull 425 °C), 2.02× (hull 480 °C); PHYS 1.55 / 1.70 / 1.92 / 2.33×. The map sits about 3× to 6× below these. Two physically excluded bounds fail: the whole footprint at 252 kW/m² on a sharp pulse (INC 963 °C), and uniform 2.2× record gross (INC 1,013 °C, hull 506 °C).

## 5. Local hotspot

The footprint forward-edge centreline is the attachment-line value, 141 kW/m² at 70° (1.19× record gross), flat along the barrel (DERIVED). The tube-wall boiling check at this hotspot is Study 3.

## 6. Cost bottom line

COST BOTTOM LINE

This study adds no hardware: the flux map and aeroheating check change no design item and add 0 t. The remaining confirmation, CFD or wind tunnel, is estimated at $0.15–0.4M (ASSUMED); no quotes were obtained. Payload penalty: nil.

## 7. Open questions

1. CFD or wind-tunnel confirmation of the windward flux on the bank footprint: the remaining confirmation item.
2. Lateral decay law (ASSUMED cos^n in the map; Lees / p^0.8 in the engineering check).
3. Shuttle-to-Starship shape transfer along the body.
4. Attachment-line transition: the turbulent-lateral bound is carried because the Poll number can exceed 250 later in the pulse (PUBLISHED criterion, Poll 1979).
5. Local forward-hotspot tube and boiling limits: wall boiling checked in Study 3; bumping open.
6. Windward back finish not stated in the record (UNKNOWN).

## 8. Sources

- Master Record Rev 2.20 and Rev 2.21, 7–8 Dec 2026.
- scht-fluxmap/: fluxmap.py, fluxmap2.py, fluxmap3.py, aeroheat.py and their \*\_out.txt.
- NASA CR-171665 / NTRS 19830024568 (STS-5 windward centreline heating).
- Li et al., Acta Aerodynamica Sinica 40(5), 2022, Table 3.
- Lees, L. (1956), laminar heat transfer over blunt-nosed bodies (2-D cylinder factors); Poll, D. I. A. (1979), attachment-line transition.
- DLR HiSST-2022 (70° angle of attack).

Ship Station — Sodium Chill Hull Study 2: Windward flux map and aeroheating · Study Rev 1.1 · CONCEPT — not SpaceX hardware · Independent concept. Not affiliated with SpaceX.
