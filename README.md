# Ship Station — Sodium Chill Hull

**CONCEPT — not SpaceX hardware**

**Craig Hoenderop**

Independent concept. Not affiliated with SpaceX.

> **SUPERSEDED.** The Ship Station Active Cooling paper states: "The Sodium Chill Hull is superseded." This repository keeps the historical Sodium Chill Hull study set. It is not the current Ship Station working baseline.

> [!IMPORTANT]
> **Errata (26 December 2026), pending Craig Hoenderop's sign-off:**
> - **Status:** the study set is ~~"current baseline"~~ → **superseded** by Ship Station Active Cooling.
> - **Board payload cost (Studies 1 and 5):** ~~$53–276k per flight~~ → **$106–276k per flight** (DERIVED from 1.06 t bare to 1.38 t installed at $100–200k/t). The ~~$53k~~ low end was the bare **5 mm** board (0.53 t). The locked **10 mm** board is 1.06 t bare / 1.38 t installed.
> - **Post length (Studies 1 and 5):** ~~144 mm~~ → **152 mm** Case A post since 15 Dec 2026 (Ø8 pin approved, "8 it is", 10:07 AM AEDT). The cold-fit PASS applies to the 144 mm post only; the board fit at 152 mm is **UNKNOWN** (not rerun, Master Record Rev 2.27).
> - **Study 6 labour:** ~~"roughly paying for one routine polish"~~ → **the about 40 h tile saving is 8–32 h short of a 48–72 h routine polish**; at mid case with a routine polish the turnaround takes 8–32 h more than today's 186 h (DERIVED from ASSUMED).
> - **Study 3 wall boiling:** PASS on Noyes–Lurie; **FAIL** on the Kutateladze wetted-arc lower bound (0.91, 0.98, 0.83) (DERIVED). The broken pressure unit in Study 3 is restored to **"kPa"**.
> - **Labels:** ~~"Every figure is labelled"~~ → labels were missing on 60 of 165 figure lines in the Rev 1.0 / Rev 0.1 drafts. The revised studies add a Label column to the results tables.
> - **Brand and attribution:** the oxide-fibre grade name → **oxide-oxide CMC**; the visual-credit byline removed; the generic affiliation phrase → **SpaceX**.

This repository holds the public study set for the Sodium Chill Hull, an independent concept for a passive, two-phase sodium thermal loop on standoffs outside a Starship hull. Hoop tubes run round the ship from belly to leeward: the windward (belly) section absorbs entry heat, the sodium boils there, and vapour carries the heat round through the same hoops to the leeward radiating bank on two axial branch headers, which radiates it through the leeward skin to the cold vacuum. On orbit, the sun warms the sodium in the bank so it starts entry liquid and flowing. Each study is its own PDF with its own link. Figures carry one of four labels: PUBLISHED (cited public source), DERIVED (calculated), ASSUMED (estimate or design choice) or UNKNOWN (not known or not yet checked). The revised studies add a Label column to their results tables. The studies were written on the internal Master Record Rev 2.22 (8 December 2026); later record changes up to Rev 2.27 (15 December 2026) are noted where they apply. The only item locked by explicit sign-off is the 10 mm windward board.

> **No item in this design is locked without Craig Hoenderop's explicit sign-off.**

## Studies (revised drafts: Studies 1–5 Rev 1.1, Study 6 Rev 0.2, 26 December 2026)

| # | Study | File | What it covers |
|---|-------|------|----------------|
| 1 | Concept and superseded baseline | [SCHT_01_Overview_Rev1.1.md](Ship_Station_Sodium_Chill_Hull_SCHT_01_Overview_Rev1.1.md) | Concept, sun warm-up on orbit, transient about 10 min exposure (ASSUMED design rule), F-a′ layout, the 10 mm windward board (1.06 t bare / 1.38 t installed, DERIVED), mass 17.34–20.64 t (DERIVED), 15 Dec 2026 two-node check (F-a′ 1.33× hottest tube 821.6–858.1 °C, DERIVED), cost bottom line, open items |
| 2 | Windward flux map and aeroheating | [SCHT_02_WindwardFlux_Rev1.1.md](Ship_Station_Sodium_Chill_Hull_SCHT_02_WindwardFlux_Rev1.1.md) | Derived windward flux map (±30–50% band), engineering-method aeroheating check (not CFD), F-a′ pass with least margin +96 K (DERIVED), CFD as the confirmation item; label column on all three results tables |
| 3 | Tube boiling and vapour transport | [SCHT_03_TubeBoilingVapour_Rev1.1.md](Ship_Station_Sodium_Chill_Hull_SCHT_03_TubeBoilingVapour_Rev1.1.md) | Noyes–Lurie wall-boiling margins PASS (≥ 1.7, DERIVED); Kutateladze wetted-arc lower bound FAIL (0.91 / 0.98 / 0.83, DERIVED); low-pressure bumping risk (coupon test); fix (a) two-end vapour exit; sourced vapour viscosity; 816–837 °C at 1.33× (DERIVED); 8.7 mm reserve bore |
| 4 | Counterflow entrainment and liquid return | [SCHT_04_LiquidReturn_Rev1.1.md](Ship_Station_Sodium_Chill_Hull_SCHT_04_LiquidReturn_Rev1.1.md) | Shared-bore return fails by 7–500× (DERIVED), less-is-more ladder, 20 external return lines (20 mm ID, +0.14 t, DERIVED), margins, open items |
| 5 | Cold-fit with the 10 mm board | [SCHT_05_ColdFit_Rev1.1.md](Ship_Station_Sodium_Chill_Hull_SCHT_05_ColdFit_Rev1.1.md) | Cold-fit PASS on the 144 mm post only; fit on the 152 mm post UNKNOWN; install gap ≥ about 21 mm, ≥ 10 mm cold leftover, about 75 mm hot leftover (DERIVED); board payload $106–276k per flight (DERIVED) |
| 6 | Leeward bank polish vs windward tile hours | [SCHT_06_Polish_Rev0.2.md](Ship_Station_Sodium_Chill_Hull_SCHT_06_Polish_Rev0.2.md) | All rates ASSUMED: polish inspection about 36 h, routine polish about 48–72 h, full re-polish about 156–396 h, against Sodium Chill Hull tile hours about 146 h mid (band about 24–485 h) (DERIVED from ASSUMED); the about 40 h tile saving does not cover a routine polish; access to the bank back UNKNOWN |

The file links above point to the local Markdown drafts. Published PDF names will be set when Craig Hoenderop approves a release.

## Revision policy

- Each study carries its own visible study revision and names the Master Record revision it is based on.
- When a study changes, only that study is re-issued with the next revision number (e.g. Rev 1.1), and its revision-history line states what changed. Earlier versions are not silently replaced.
- The studies are updated as the work goes on; open items are listed in each study.

## Revision history

- Rev 1.0 (8 December 2026): first public release of all five studies, based on Master Record Rev 2.22.
- Rev 1.1 (10 December 2026): adds Study 6, leeward bank polish vs windward tile hours (Rev 0.1, all rates ASSUMED).
- Rev 1.2 (26 December 2026): superseded banner and CONCEPT line; errata block above; Studies 1–5 revised to Rev 1.1 and Study 6 to Rev 0.2; label claim corrected; the visual-credit byline removed; SpaceX restored.
