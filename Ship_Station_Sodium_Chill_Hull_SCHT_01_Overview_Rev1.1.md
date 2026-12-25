# Ship Station — Sodium Chill Hull: concept and superseded baseline

**CONCEPT — not SpaceX hardware**

> **SUPERSEDED.** The Ship Station Active Cooling paper states: "The Sodium Chill Hull is superseded." This study set is kept as the historical Sodium Chill Hull record. It is not the current Ship Station working baseline.

No item in this design is locked without Craig Hoenderop's explicit sign-off.

Ship Station — Sodium Chill Hull · Study 1 of 6 · Independent engineering write-up · December 2026

**Study Rev 1.1** · Based on Master Record Rev 2.22 for the study figures; later record changes to Rev 2.27 (15 Dec 2026) are noted where they apply · 26 December 2026

Revision history: Rev 1.0 (8 Dec 2026): first public release. Rev 1.1 (26 Dec 2026): superseded banner and CONCEPT line added; the study count corrected from five to six; the oxide-fibre grade name replaced by "oxide-oxide CMC"; board payload cost restated on the locked 10 mm board (~~$53–276k~~ → **$106–276k per flight**); 144 mm post noted against the 15 Dec 2026 move to the 152 mm post; 15 Dec 2026 two-node windward-mass result added; Master Thermal Design Record citation updated from Rev 1.1 to Rev 1.3; hull alloy basis stated; label column completed; the visual-credit byline removed; SpaceX restored in the affiliation line.

**Craig Hoenderop** · Independent concept. Not affiliated with SpaceX.

SUMMARY

- **Concept.** A passive, two-phase sodium loop on standoffs outside the Starship hull. The hoop tubes run round the ship from belly to leeward: the windward (belly) section absorbs entry heat and the sodium boils there; vapour carries the heat round through the same hoops to the external leeward radiating bank (359.4 m², DERIVED, on two axial branch headers), which radiates it through the leeward skin to the cold vacuum, condenses the vapour, and the liquid returns.
- **Starting condition.** Sun warm-up is the reentry standard: on orbit, the sun warms the sodium in the bank so it starts entry molten and flowing, above sodium's 97.8 °C melting point (PUBLISHED, Golden & Tokar, ANL-7323). Every entry study starts from 121 °C (DERIVED), or 134 °C in the worst-case LEO attitude (ASSUMED).
- **Time in scope.** Heat effects are judged over the real exposure with transient heat soak, about 10 min above 649 °C and about 13 min above 538 °C per entry (ASSUMED design rule, 6 Dec 2026; no trajectory source is cited for these two times).
- **Baseline layout of this study set.** F-a′: windward collecting area 265.2 m², leeward radiating area 359.4 m² on two axial branch headers; windward flap zone stays tiled (DERIVED).
- **Only locked item.** The 10 mm microporous refractory board (1200 °C grade), windward (see below) (LOCKED, Craig Hoenderop, 7 Dec 2026).
- **System mass.** 17.34–20.64 t, including the 20 liquid return lines (+0.14 t) (DERIVED). This total was built on the 144 mm post; the post-mass change to the 152 mm post (+3.26 kg per ship, DERIVED, Pin Diameter Study Rev 1.1) is not rolled into it.
- **Status.** Superseded by Ship Station Active Cooling. On paper, F-a′ passed every mapped and engineering-method heating case in the Rev 2.22 basis. The 15 Dec 2026 two-node check (Section 5a) puts the hottest windward tube at 821.6–858.1 °C at F-a′ 1.33× (DERIVED): PASS on 870 °C, and PASS on the 845 °C 25 K rule except on the old 0.474 sonic constant (858.1 °C, FAIL on 845 °C).

## 1. Concept and primary design objective

Primary design objective (Craig Hoenderop, 6 Dec 2026; baseline of this study set): the ship is a round metal tube. External radiator tubes on the windward side absorb entry heat; external radiator tubes on the leeward side dump heat through the leeward skin to the cold vacuum. Sodium is the heat-transfer medium circulating between the two external banks. Nothing (no pipes, no thermal-exchange hardware) goes inside the pressure vessel or anywhere near cryo propellant, oxygen or locks. All sodium hardware is external. Sodium risers run only on the outside of the hull, on standoffs, at non-tank stations. The first mission ship must keep a cargo bay door for payload deployment, and the riser routing and leeward layout must not block it.

The sodium sits on standoffs only, never in the pressure wall (current baseline design rule). Hull alloy basis: the Sodium Chill Hull records model the hull as 301 stainless steel, 3.97 mm (Master Thermal Design Record Rev 1.3; Hull Inner Face FE Thermal Rev 1.0). The later Ship Station Active Cooling paper uses a 3.97 mm 304L hull. The two alloys are not reconciled in this study set (UNKNOWN which alloy a built hull would use). Sodium embedded in the wall is shown to burst on the first hot pass (hoop about 680 MPa against about 100 MPa hot yield, both ASSUMED).

## 2. Standard conditions for every entry study

- **Sun warm-up (purpose: viscosity).** On orbit, sunlight warms the sodium in the external bank so it starts entry liquid and flowing, not frozen. The 134 °C start is above sodium's 97.8 °C melting point (PUBLISHED, Golden & Tokar, ANL-7323). Every entry study starts from 121 °C (DERIVED); 134 °C is used for the worst-case LEO attitude with an Earth view factor of 0.3 (ASSUMED); front ε = 0.85 and α/ε = 1 (both ASSUMED). No credit is taken for a colder coupled-loop start until micro-g priming is shown (UNKNOWN).
- **Transient thermal timeframe.** The exposure is transient, not steady state: about 10 min above 649 °C and about 13 min above 538 °C per entry (ASSUMED design rule, 6 Dec 2026). The governing case is near-empty main tanks, with the skin backed only by ullage gas. For reference, on the earlier leeward 645.9 m² bank the record gives the bank above 649 °C for 8.7 min and above 538 °C for 11.5 min (DERIVED).
- **Limits used.** Bank 870 °C, with a 25 K rule giving an 845 °C working limit for the vapour-transport check; hull 425 °C, with a 480 °C check (all four are ASSUMED design gates, recorded in the Master Thermal Design Record).

## 3. Baseline layout F-a′

| Item | Value | Label | Source |
| --- | --- | --- | --- |
| Layout F-a′ | Leeward flap zone back on two axial branch headers, so 359.4 m² is radiating. Windward flap zone stays tiled. Windward collecting area 265.2 m²; mid-case scaled load 15.91 MW. Headers about 13 m each, Ø205–265 mm, sized for about 3.3 MW of vapour each at Mach 0.5–0.3. | DERIVED | Bank Length Check Rev 1.0; high-heat reruns (record Rev 2.7) |
| Tube bank | 10 mm OD × 0.7 mm wall (8.6 mm ID) 316H tubes at 20 mm pitch with a 1 mm web, on standoffs. Hoop tubes run round the ship from belly to leeward and act as their own crossovers; 180 door-zone stubs (90 per side) are fed from one end only. | ASSUMED (design choice); windward = leeward spec ASSUMED | Record (streamlined rerun Rev 1.0; Rev 2.21) |
| Peaks at ε 0.85 (lumped model, before the 15 Dec 2026 two-node check) | 1.10 / 1.22 / 1.33× load (17.5 / 19.4 / 21.2 MW): 748.2 / 774.8 / 797.7 °C (121 °C start); 134 °C start within 0.6 K. | DERIVED | Thermal rerun scripts (record) |
| Margin and skin | 72–140 K against the 870 °C limit; at least 25 K at every factor even without the optional ε 0.92 coating. Skin 293–349 °C, under the 425 °C limit. | DERIVED | Thermal rerun scripts (record) |
| Back finish | No back shield. Leeward bank back polished, ε ≤ 0.15 (required condition, with an inspection item). Leeward backup board 0 mm. Worst held-polish case 1.33× from 134 °C: leeward bank 841.7 °C (28.3 K under 870 °C), leeward hull 375.9 °C. | DERIVED from ASSUMED paper flux | Record Rev 2.14, Rev 2.18 |
| Tile count | About 18,000 → 14,100, a 22% cut. A hit to the primary objective. | DERIVED, linear | Bank Length Check Rev 1.0 |

## 4. Windward backup layer: the one locked item

**LOCKED at 10 mm** by Craig Hoenderop on 7 Dec 2026 (about 1:02 PM AEDT, by voice; record Rev 2.15): a microporous alumina refractory board (1200 °C grade) on the hull under the windward bank, the single thermal layer replacing the removed belly blanket and foil, covering the post doublers with Ø30 cut-outs at each post.

**Post length.** This study was written on the 144 mm Case A post (Master Record Rev 2.22). On 15 Dec 2026 at 10:07 AM AEDT Craig Hoenderop approved the Ø8 bracket pin ("8 it is"), and the Master Record (Rev 2.26, latest Rev 2.27) moved the Case A post from 144 mm to 152 mm foot-to-tip (60 g, about 62.0 kg per ship, DERIVED). The Ø8 pin is current baseline, not locked.

Passive margin for a dry failed-loop entry at 10 mm: far-field hull peak 222 / 238 / 265 °C and post foot 227 / 247 / 292 °C at 1.0 / 1.33 / 2.0× flux, against 653 / 771 / 959 °C with no layer (425 °C limit) (DERIVED from ASSUMED flux). The 2.0× post-foot peak fell from 419 °C at 5 mm to 292 °C at 10 mm. 

**Board mass basis (DERIVED).** Over the 265.2 m² windward collecting area: the earlier 5 mm board is 2.0 kg/m², 0.53 t bare / about 0.69 t installed; the locked 10 mm board is 4.0 kg/m², 1.06 t bare / about 1.38 t installed (installed factor ×1.3 ASSUMED). The 0.53 t figure belongs to the 5 mm board only. A sodium-leak soak of the board is accepted as a known failure mode, not a design driver (Craig Hoenderop, record Rev 2.16): after any leak the board is treated as failed and replaced. The cold-fit of this board is Study 5: it passed on the 144 mm post, and the fit on the 152 mm post is UNKNOWN (not rerun).

## 5. What the later checks added (Studies 2–5)

| Check | Result | Baseline outcome of this study set |
| --- | --- | --- |
| Windward flux map and engineering-method aeroheating (Rev 2.20, 2.21), Study 2 | Area-weighted flux on the bank is 0.48–0.97× the record gross by the engineering-method aeroheating check (60–70° angle of attack, up to the +50% band) (DERIVED). The earlier Rev 2.20 Shuttle-calibrated map gave 0.25–0.47× (DERIVED), which the Rev 2.21 check supersedes because the barrel attachment line does not decay like the Shuttle centreline. F-a′ passes every case; least margin +96 K (DERIVED, not CFD). | CFD or wind-tunnel confirmation remains open. |
| Tube boiling and vapour transport (Rev 2.21), Study 3 | PASS on wall CHF against measured Noyes–Lurie burnout (margin ≥ 1.7, DERIVED). FAIL on the Kutateladze wetted-arc lower bound at 0.91 (hotspot ×1.5, INC), 0.98 (centreline hotspot 1.19×, PHYS) and 0.83 (hotspot ×1.5, PHYS) (DERIVED; logged as FAIL in Master Record Rev 2.25). Fix (a), two-end vapour exit on every hoop: bank 816–837 °C at 1.33× (DERIVED). | Fix (a), 0 t. 8.7 mm bore held in reserve. Low-pressure bumping needs a coupon test. |
| Counterflow entrainment and liquid return (Rev 2.22), Study 4 | Liquid and vapour sharing the same 8.6 mm bore fails by 7–500× (DERIVED). | 20 external liquid return lines, 20 mm ID, inside the mould line, +0.14 t (DERIVED). |
| Cold-fit with the 10 mm board (Rev 2.19), Study 5 | The 10 mm board passes the cold-fit stack on the 144 mm post; install/lock gap ≥ about 21 mm (DERIVED). Fit on the 152 mm post: UNKNOWN (not rerun). Windward post length for the post-length case: UNKNOWN. | Case A cold-fit item closed at 144 mm only; 316H CTE and board compression curve open. |

## 5a. Two-node windward-mass check (15 Dec 2026)

The earlier models gave the windward tubes no thermal mass of their own: only the leeward bank area multiplied the tube and sodium mass. The 15 Dec 2026 check adds a windward node with its own mass, coupled to the leeward node by vapour transport (fix (a), two-end exit, 8.6 mm bore). Basis: INC mode, 134 °C start, ε 0.85, 10 mm board, dull windward back, polished leeward back ε 0.15; gates 870 °C and 845 °C (25 K rule). Windward mass on F-a′: 3.33 t (3.23 t steel + 103 kg sodium) (DERIVED; windward = leeward spec ASSUMED). All results DERIVED.

| Case | Earlier bank (as run) | Two-node leeward bank | Two-node windward (hottest tube) | 870 °C / 845 °C on hottest tube | Label |
| --- | --- | --- | --- | --- | --- |
| F-a′ 1.0× | 759.6 °C | 739.3–748.3 °C | 780.1–827.0 °C | PASS / PASS | DERIVED |
| F-a′ 1.33× | 841.7 °C | 812.9–832.0 °C | 821.6–858.1 °C | PASS / PASS on the exact monatomic sonic constant 0.726 and on Mach 0.5; PASS / FAIL on the old 0.474 constant only (858.1 °C) | DERIVED |
| V4 (+18 m barrel) 1.0× | 805.0 °C | 767.2–785.6 °C | 780.6–827.0 °C | PASS / PASS | DERIVED |
| V4 (+18 m barrel) 1.33× | 892.3 °C (FAIL / FAIL) | 849.1–862.3 °C | 854.1–866.6 °C | PASS / FAIL | DERIVED |

PHYS mode, 1.33×: F-a′ two-node leeward 718.2 °C, windward 793.4 °C; V4 two-node leeward 753.9 °C, windward 793.4 °C (DERIVED); all pass both gates. Leeward hull falls 9–14 K and stays at or under 425 °C; windward hull under the board 242–246 °C (DERIVED).

Reading (DERIVED): on F-a′ at 1.33× the leeward bank peak falls from 841.7 °C to 812.9–832.0 °C, but the hottest tube is the windward evaporator at 821.6–858.1 °C, so there is no real gain on the gate quantity. The verdict is unchanged (PASS) except on the old 0.474 sonic constant. This check is not in Master Record Rev 2.27.

## 6. Mass

| Item | Value | Label |
| --- | --- | --- |
| **System mass, baseline of this study set (Rev 2.22, 144 mm post)** | **17.34–20.64 t**, against an all-tile ship at 11.0–13.2 t (the record's penalty of +6.2 to 7.3 t is on the earlier 17.2–20.5 t figure) | DERIVED, Master Thermal Design Record Rev 1.3 |
| 20 external liquid return lines (Rev 2.22) | +0.14 t (73 kg steel + 67 kg sodium) | DERIVED |
| Earlier-revision comparison: system mass before Rev 2.22 | 17.2–20.5 t (superseded by 17.34–20.64 t) | DERIVED, Master Thermal Design Record Rev 1.3 |
| 8.7 mm bore reserve | +0.13 t, held in reserve, not included in the total | DERIVED, record Rev 2.21 |
| Post change to 152 mm (15 Dec 2026) | +3.26 kg per ship over the 144 mm post; not rolled into the total above | DERIVED, Pin Diameter Study Rev 1.1 |

## 7. Cost bottom line

COST BOTTOM LINE (US dollars; all unit prices ASSUMED unless stated; no figure is a quote)

- Thermobelly system hardware versus all-tile: $2.3M–$5.5M versus $3.6M–$4.5M (18,000 × $200–250), about break-even (ASSUMED, Master Thermal Design Record Rev 1.3).
- Bank fitted to the real barrel: about +6,400 tiles kept, +$0.8–1.6M per ship build (DERIVED from ASSUMED rates, Bank Length Check Rev 1.0). The Rev 1.0 wording "roughly break-even to +$1M per ship" is withdrawn because it contradicted the +$0.8–1.6M figure on the same line.
- F-a′ branch headers: parts $25–135k, test $0.2–0.5M (ASSUMED); payload about $50–180k per flight (DERIVED from header mass at $100–200k/t, ASSUMED rate).
- Windward 10 mm board: parts and install about $0.08–0.40M at $300–1,500/m² (ASSUMED); payload about ~~$53–276k~~ **$106–276k per flight** (DERIVED from 1.06 t bare to 1.38 t installed at $100–200k/t, ASSUMED rate) (Refractory Backup Layer Feasibility Rev 1.0). The ~~$53k~~ low end was 0.53 t × $100k/t, the bare 5 mm board, and does not apply to the locked 10 mm board. Check: 1.06 × 100 = 106; 1.38 × 200 = 276.
- 20 liquid return lines: payload about $14–28k per flight at $100–200k/t (ASSUMED rate; DERIVED from +0.14 t); hardware cost not priced (UNKNOWN).
- Vapour path fix (a): 0 t, cost nil added (ASSUMED). 8.7 mm reserve bore: +0.13 t, not priced (UNKNOWN).
- Open confirmation costs: CFD or wind-tunnel $0.15–0.4M (ASSUMED, no quotes obtained); oxide-oxide CMC bracket coupon test $10k–$25k (ASSUMED); sodium boiling coupon test: not priced (UNKNOWN).

## 8. Open questions

1. CFD or wind-tunnel confirmation of the windward flux map (Study 2) (UNKNOWN until run).
2. Low-pressure sodium bumping / incipient-boiling superheat: needs a sodium coupon test (Study 3). Kutateladze wetted-arc lower bound FAIL (Study 3) (UNKNOWN until tested).
3. Return-line routing and tie-ins to the hoop bottoms and leeward headers; the 20 µm screen pore (ASSUMED); the zero-g one-line-lost margin of 1.9×, against a required margin that is not stated (UNKNOWN) (Study 4); deceleration-direction alignment (ASSUMED).
4. 316H thermal expansion above 700 °C and the board compression curve (Study 5) (UNKNOWN).
5. Cold-fit of the 10 mm board on the 152 mm post: not rerun (UNKNOWN) (Study 5).
6. Max Q check of the axial branch headers and the hinge interface; CFD or wind-tunnel at Mach 0.9–1.3 and panel test for the edge ramps (UNKNOWN until run).
7. Raceway / flight-termination range-safety policy: if the raceways must be left uncovered, the bank drops to 294 m² and 902 °C, a fail (DERIVED).
8. Leeward launch locks are not yet recorded; Door Slide Path rerun pending; replacement-rate effect not modelled.
9. Knock-on counts for F-a′ to be re-derived (header welds about 3,230; field posts about 800; door-side caps 600) (DERIVED).
10. Windward back finish not stated (UNKNOWN); 316H hot-yield coupons not yet run.
11. Hull alloy basis, 301 in the Sodium Chill Hull records against 304L in Ship Station Active Cooling (UNKNOWN).

## 9. Sources

- Master Record: Option A Booster Station and Sodium Chill Hull, Rev 2.22, 8 Dec 2026 (internal); later revisions to Rev 2.27, 15 Dec 2026 (Ø8 pin and 152 mm post, Rev 2.26; Kutateladze lower-bound FAIL, Rev 2.25).
- Sodium Chill Hull Master Thermal Design Record Rev 1.3, 6 Dec 2026 (Rev 1.0 cited Rev 1.1, 4 Dec 2026); Bank Length Check Rev 1.0, 6 Dec 2026.
- Refractory Backup Layer Feasibility Rev 1.0, 7 Dec 2026.
- Pin Diameter Study Ø8 vs Ø6 Rev 1.1, 15 Dec 2026.
- Windward-bank mass check (two-node), 15 Dec 2026.
- Study calculation sets: flux map, aeroheat and tube boiling; vapour transport; entrainment and liquid return.
- Companion studies: Study 2 Windward flux map and aeroheating check; Study 3 Tube boiling and vapour transport; Study 4 Counterflow entrainment and liquid return lines; Study 5 Cold-fit with the 10 mm board; Study 6 Leeward bank polish vs windward tile hours.

Ship Station — Sodium Chill Hull Study 1: Overview · Study Rev 1.1 · CONCEPT — not SpaceX hardware · Independent concept. Not affiliated with SpaceX.
