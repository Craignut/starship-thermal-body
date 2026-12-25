# Ship Station — Sodium Chill Hull: cold-fit with the 10 mm board

**CONCEPT — not SpaceX hardware**

No item in this design is locked without Craig Hoenderop's explicit sign-off.

Ship Station — Sodium Chill Hull · Study 5 of 6 · Independent engineering write-up · December 2026


**Study Rev 1.1** · Based on Master Record Rev 2.22 for the cold-fit result; post length updated to the Master Record Rev 2.26 / Rev 2.27 baseline · 26 December 2026

Revision history: Rev 1.0 (8 Dec 2026): first public release. Rev 1.1 (26 Dec 2026): superseded banner and CONCEPT line added; the study count corrected from five to six; cold-fit PASS limited to the 144 mm post, with the fit on the 15 Dec 2026 152 mm post stated as UNKNOWN (not rerun) and the windward post-length assessment stated as UNKNOWN; board payload cost restated on the locked 10 mm board (~~$53–276k~~ → **$106–276k per flight**); 0.5 mm tolerance relabelled from PUBLISHED to ASSUMED because its source is an internal record; 85 mm travel envelope noted as 84 mm on its rounded parts; internal tracking codes removed from Sources; the visual-credit byline removed; SpaceX restored in the affiliation line.

**Craig Hoenderop** · Independent concept. Not affiliated with SpaceX.

> **SUPERSEDED.** The Ship Station Active Cooling paper states: "The Sodium Chill Hull is superseded." This study is kept as the historical Sodium Chill Hull record.

SUMMARY

- **Question.** Does the 10 mm windward board fit in the gap between the hull and the windward bank on the Case A post, with generous clearance under the bridge rule?
- **Result (record Rev 2.19).** YES, on the 144 mm post only. The 10 mm board passes the cold-fit stack on the 144 mm post (DERIVED).
- **Post length since 15 Dec 2026.** Craig Hoenderop approved the Ø8 bracket pin on 15 Dec 2026 at 10:07 AM AEDT ("8 it is"), and the Master Record (Rev 2.26, latest Rev 2.27) moved the Case A post from 144 mm to 152 mm foot-to-tip (DERIVED). Master Record Rev 2.27 records that the Study 5 cold-fit was run on the 144 / 229 mm post and not rerun at 152 / 237 mm. The board fit on the 152 mm post is therefore UNKNOWN.
- **Windward post length.** The windward posts were not assessed for the post-length case, so that assessment is UNKNOWN.
- **Install/lock gap.** Hull skin to bank underside, cold: at least about 21 mm as current baseline (10 mm board + 0.5 mm thickness tolerance (ASSUMED; source is internal record Rev 2.19, no public source cited) + 10 mm residual) (DERIVED).
- **Leftovers.** Cold leftover ≥ 10 mm after tolerance; hot entry leftover about 75 mm (DERIVED).
- **Old line withdrawn.** The earlier "about 5 mm left" came from subtracting 10 mm from an ASSUMED 15 mm cold gap that added a hot bank and a cryo hull that do not occur together.
- **Cost.** No mass or cost change.

## 1. The layer being fitted

**LOCKED at 10 mm** by Craig Hoenderop on 7 Dec 2026 (record Rev 2.15): a microporous alumina refractory board (1200 °C grade) on the hull side under the windward bank (265.2 m² F-a′ collecting area, DERIVED), covering the post doublers, with a Ø30 cut-out at each post (144 mm post when this study was written; 152 mm post since 15 Dec 2026). It is the single thermal layer between hull and windward bank; the old belly blanket (25 mm gap + 316 foil + RCF felt) was removed from the baseline (record Rev 2.11). The layer is hull-fixed, not bank-fixed, so the in-plane strip-to-hull shift is taken at the cut-out, not as a shear load in the board.

Failed-loop passive margin at 10 mm: far-field hull peak 222 / 238 / 265 °C and post foot 227 / 247 / 292 °C at 1.0 / 1.33 / 2.0× flux, against 653 / 771 / 959 °C with no layer (425 °C limit) (DERIVED from ASSUMED flux).

## 2. Posts and gaps

| Item | Value | Label |
| --- | --- | --- |
| Post, Case A (selected), as used in this cold-fit | 144 mm foot-to-tip; the 100 mm standoff gap is the maximum hot gap | ASSUMED (design choice, Craig Hoenderop, 7 Dec 2026); superseded for post length by 152 mm on 15 Dec 2026 |
| Post, Case A, since 15 Dec 2026 | 152 mm foot-to-tip, with the Ø8 pin; 60 g, about 62.0 kg per ship | DERIVED; current baseline, not locked. Cold-fit not rerun at 152 mm: fit UNKNOWN |
| Old cold gap reading | Cold gap about 15 mm, from 100 mm minus the 85 mm radial travel envelope (71 mm strip growth + 13 mm hull cryo shrink; the rounded parts sum to 84 mm, and the unrounded inputs behind 85 mm are not stated here, UNKNOWN) | ASSUMED |
| Old leftover | "About 5 mm left" at 10 mm board: 15 − 10 mm. Withdrawn (Section 3). | DERIVED from ASSUMED |
| Board thickness tolerance | 0.5 mm | ASSUMED (source is internal record Rev 2.19; no public source cited) |

## 3. Cold-fit result (record Rev 2.19)

The old "about 5 mm left" line is withdrawn: it was 10 mm subtracted from an ASSUMED 15 mm cold gap (100 mm minus the 85 mm travel envelope), which added a hot bank and a cryo hull that do not occur together, and the leftover was skimpy under the bridge rule.

| Gap | Value | Label |
| --- | --- | --- |
| Install/lock gap (hull skin to bank underside, cold) | ≥ about 21 mm = 10 mm board + 0.5 mm thickness tolerance + 10 mm residual | Current baseline (DERIVED) |
| Cold leftover after tolerance | ≥ 10 mm | DERIVED |
| Hot entry leftover | About 75 mm | DERIVED |

Optional: recess the board over the 2 mm doublers (ASSUMED) so the 2 mm bump (ASSUMED) does not eat the residual. The Case A cold-fit open item is closed for the 144 mm post only. It is not closed for the 152 mm post (UNKNOWN). Bridge rule (Craig Hoenderop, 6 Dec 2026): for thermal-exchange hardware, when tolerances or clearances are needed, put them in generously, never skimpy.

## 4. Cost bottom line

COST BOTTOM LINE

No mass or cost change from the cold-fit (record Rev 2.19). The 10 mm board itself is about 1.06 t bare / 1.38 t installed (installed factor ×1.3 ASSUMED); parts and install about $0.08–0.40M at $300–1,500/m² (ASSUMED); payload about ~~$53–276k~~ **$106–276k per flight** (DERIVED from 1.06 t bare to 1.38 t installed at $100–200k/t, ASSUMED rate). The ~~$53k~~ low end came from 0.53 t, the bare 5 mm board (2.0 kg/m² over 265.2 m²), and does not apply to the locked 10 mm board (4.0 kg/m², 1.06 t bare) (Refractory Backup Layer Feasibility Rev 1.0).

## 5. Open questions

1. 316H thermal expansion above 700 °C: published data needed (UNKNOWN).
2. Board compression curve: no published strain-at-load (UNKNOWN).
3. Windward posts not yet assessed for the post-length case (UNKNOWN).
4. Whether to recess the board over the 2 mm doublers (ASSUMED dimensions) (optional).
5. Cold-fit of the 10 mm board on the 152 mm post: not rerun (UNKNOWN).

## 6. Sources

- Pin Diameter Study Ø8 vs Ø6 Rev 1.1, 15 Dec 2026 (152 mm post).
- Master Record Rev 2.19 (cold-fit), Rev 2.15 (10 mm board), Rev 2.11 (belly blanket removed), 7 Dec 2026.
- Refractory Backup Layer Feasibility Rev 1.0, 7 Dec 2026.
- Through-Radiator Post Geometry Check Rev 1.0, 7 Dec 2026 (post length Case A).

Ship Station — Sodium Chill Hull Study 5: Cold-fit with the 10 mm board · Study Rev 1.1 · CONCEPT — not SpaceX hardware · Independent concept. Not affiliated with SpaceX.
