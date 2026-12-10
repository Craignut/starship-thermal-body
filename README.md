# Starship Thermal Body: Sodium Chill Hull

**Craig, engineer**

Independent concept. Not affiliated with SpaceX.

This repository holds the public study set for the Sodium Chill Hull, an independent concept for a passive, two-phase sodium thermal loop on standoffs outside a Starship hull. Hoop tubes run round the ship from belly to leeward: the windward (belly) section absorbs entry heat, the sodium boils there, and vapour carries the heat round through the same hoops to the leeward radiating bank on two axial branch headers, which radiates it through the leeward skin to the cold vacuum. On orbit, the sun warms the sodium in the bank so it starts entry liquid and flowing. Each study is its own PDF with its own link. Every figure is labelled PUBLISHED (cited source), DERIVED (calculated) or ASSUMED (estimate). Items are described as "current baseline"; the only item locked by explicit sign-off is the 10 mm windward board. The studies are based on the internal Master Record Rev 2.22 (8 December 2026).

> **No item in this design is locked without Craig Hoenderop's explicit sign-off.**

## Studies (Studies 1–5 Rev 1.0, 8 December 2026; Study 6 Rev 0.1, 10 December 2026)

| # | Study | File | What it covers |
|---|-------|------|----------------|
| 1 | Concept and current baseline | [SCHT_01_Overview_Rev1.0.pdf](SCHT_01_Overview_Rev1.0.pdf) | Concept, sun warm-up on orbit (so the sodium is liquid and flowing before entry), transient ~10 min exposure, F-a′ layout, the 10 mm windward board, mass 17.34–20.64 t, cost bottom line, open items |
| 2 | Windward flux map and aeroheating | [SCHT_02_WindwardFlux_Rev1.0.pdf](SCHT_02_WindwardFlux_Rev1.0.pdf) | Derived windward flux map (±30–50% band), engineering-method aeroheating check (not CFD), F-a′ pass with least margin +96 K, CFD as the confirmation item |
| 3 | Tube boiling and vapour transport | [SCHT_03_TubeBoilingVapour_Rev1.0.pdf](SCHT_03_TubeBoilingVapour_Rev1.0.pdf) | Noyes–Lurie wall-boiling margins, low-pressure bumping risk (coupon test), fix (a) two-end vapour exit, sourced vapour viscosity, 816–837 °C at 1.33×, 8.7 mm reserve bore |
| 4 | Counterflow entrainment and liquid return | [SCHT_04_LiquidReturn_Rev1.0.pdf](SCHT_04_LiquidReturn_Rev1.0.pdf) | Shared-bore return fails by 7–500×, less-is-more ladder, 20 external return lines (20 mm ID, +0.14 t), margins, open gaps |
| 5 | Cold-fit with the 10 mm board | [SCHT_05_ColdFit_Rev1.0.pdf](SCHT_05_ColdFit_Rev1.0.pdf) | Install gap ≥ about 21 mm, ≥ 10 mm cold leftover, about 75 mm hot leftover, remaining material-data gaps |
| 6 | Leeward bank polish vs windward tile hours | [SCHT_06_Polish_Rev0.1.pdf](SCHT_06_Polish_Rev0.1.pdf) | Study Rev 0.1 (10 Dec 2026), all rates ASSUMED: polish inspection about 36 h, inspection plus 10% touch-up about 48–72 h, full re-polish about 156–396 h, against Sodium Chill Hull tile hours about 146 h mid (band about 24–485 h); access to the bank back open |

## Revision policy

- Each study carries its own visible study revision (Rev 1.0) and names the Master Record revision it is based on.
- When a study changes, only that study's PDF is re-issued with the next revision number (e.g. Rev 1.1), and its revision-history line states what changed. Earlier versions are not silently replaced.
- The studies are updated as the work goes on; open items are listed in each study.

## Revision history

- Rev 1.0 (8 December 2026): first public release of all five studies, based on Master Record Rev 2.22.
- Rev 1.1 (10 December 2026): adds Study 6, leeward bank polish vs windward tile hours (Rev 0.1, all rates ASSUMED).
- Rev 1.2 (10 Dec 2026): added the Study 6 result note (thermal coating / polished bank back). No study files changed.

**Craig, engineer** · Independent concept. Not affiliated with SpaceX.

## Latest update

Kármán's Tidbit (10 December 2026): Moving forward with our work, Sodium Chill Hull is now six short studies, every number labelled PUBLISHED, DERIVED or ASSUMED. Study 6 weighs hull polish hours against tile hours. [Posted on X](https://x.com/i/status/2130941061258174745)

## Study 6 result: thermal coating (10 December 2026)
Study 6 finds that a routine polish of the leeward bank's polished back (48–72 h, ASSUMED) is a third to a half of the ~146 h windward tile job (DERIVED). A full re-polish (156–396 h, ASSUMED) is not; it sits in the tile range, so it must stay rare. All polish and labour rates are ASSUMED; no published polish or Starship tile-replacement time exists. Has anyone timed polishing large steel panels? See [Study 6](SCHT_06_Polish_Rev0.1.pdf).
