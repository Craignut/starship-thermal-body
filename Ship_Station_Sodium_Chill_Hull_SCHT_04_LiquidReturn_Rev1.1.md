# Ship Station — Sodium Chill Hull: counterflow entrainment and liquid return lines

**CONCEPT — not SpaceX hardware**

No item in this design is locked without Craig Hoenderop's explicit sign-off.

Ship Station — Sodium Chill Hull · Study 4 of 6 · Independent engineering write-up · December 2026


**Study Rev 1.1** · Based on Master Record Rev 2.22 · 26 December 2026

Revision history: Rev 1.0 (8 Dec 2026): first public release. Rev 1.1 (26 Dec 2026): superseded banner and CONCEPT line added; the study count corrected from five to six; label column added to the criteria and ladder tables; geometry and margin lines labelled; the soft margin wording replaced by the 1.9× figure and UNKNOWN, because no required margin is recorded; the visual-credit byline removed; SpaceX restored in the affiliation line.

**Craig Hoenderop** · Independent concept. Not affiliated with SpaceX.

> **SUPERSEDED.** The Ship Station Active Cooling paper states: "The Sodium Chill Hull is superseded." This study is kept as the historical Sodium Chill Hull record.

SUMMARY

- **Counterflow entrainment (record Rev 2.22).** If liquid sodium has to return through the same 8.6 mm bore that carries the outgoing vapour, it fails at 1.33× (21.2 MW), 780–837 °C. The exit margin against the published flooding criteria is 0.11–0.15 (Kutateladze), about 0.004 (Wallis C = 1.0) and 0.02–0.03 (Busse–Kemme We = 1), a miss of 7–500× (DERIVED).
- **Why a separate path works.** Entry deceleration drives liquid to the belly: a driving head of 63 kPa (DERIVED; 1 g ASSUMED), against an exit vapour momentum flux of 15–18 kPa at 816–837 °C (36.5 kPa at 780 °C) and a vapour viscous drop of about 1.5 kPa (DERIVED).
- **Less-is-more ladder.** Groove in the existing bore: FAIL. Internal artery in each hoop: FAIL on vapour transport (bank 875 °C, DERIVED). Partial windward wick: FAIL. External return lines: PASS.
- **Current baseline.** 20 external liquid return lines, 20 mm ID × 14.1 m each, inside the mould line, from the leeward bank/headers back to the hoop bottoms. +0.14 t (73 kg steel + 67 kg sodium) (DERIVED). Margins 10.5× at 1 g entry (one line lost 9.6×); zero-g capillary 2.1× (one line lost 1.9×) (DERIVED from ASSUMED 1 g and 20 µm pore).
- **Without return.** The windward sodium inventory would boil dry in about 19 s (DERIVED), so a return path is not optional.

## 1. The counterflow problem

The vapour-transport check (Study 3) left one open question: how liquid sodium gets back to the windward tubes. Basis: 938 tubes, 58.1 mm² bore each, heated half-hoop run 7.07 m (DERIVED). At 1.33× the vapour leaving each hoop reaches exit Mach 0.37–0.63 over 780–837 °C (DERIVED).

| Criterion (published form) | Exit margin, limit / actual, 780–837 °C | Source of correlation | Label |
| --- | --- | --- | --- |
| Kutateladze CCFL, Ku = 3.2 | 0.11–0.15 | PUBLISHED form; air/water and steam/water data | DERIVED |
| Wallis flooding, horizontal stratified counter-current flow, C = 1.0 | about 0.004 | Wallis 1969, PUBLISHED form | DERIVED |
| Wallis flooding, C = 0.7 | about 0.002 | Wallis 1969, PUBLISHED form | DERIVED |
| Busse–Kemme entrainment, We = 1 | 0.02–0.03 | PUBLISHED form | DERIVED |

Wallis dimensionless vapour velocity at the exit, j\_G\*, is 15–20 against a limit of 0.49–1.0 (DERIVED). A slope-corrected Wallis check along the heated windward half-hoop (limit scaled by sin θ, DERIVED scaling, ASSUMED form) gives a margin below 1 over the whole run.

**Applicability flags.** These correlations come from air/water and steam/water pipe data at 1 g (ASSUMED reference condition); no liquid-metal counterflow data was found. The hoop slope changes from near-horizontal at the belly bottom to vertical at the flank. The deceleration direction relative to the hoop is not verified. The flow is likely annular.

## 2. Driving head for a separate liquid path

- Entry deceleration 1 g (ASSUMED), along −flight; angle of attack 70° to the axis (PUBLISHED, DLR HiSST-2022). The cross-axis component sin 70° = 0.94 g is belly-ward and drives liquid along the hoop to the belly (ASSUMED alignment).
- Belly-to-leeward head over 9 m: 63.0 kPa (DERIVED). The axial component (0.34 g) is normal to the hoop planes and gives no drive along the hoop.
- Against this: exit vapour momentum flux 15–18 kPa at 816–837 °C (36.5 kPa at 780 °C) and laminar vapour pressure drop about 1.5 kPa (DERIVED). Result: OK for separated paths. (A separate script quotes 66.4 kPa for 1 g × 9 m vertical, DERIVED; the 63 kPa used here is the 0.94 g cross-axis case.)
- On orbit, while the sun warms the sodium so it is liquid and flowing before entry, there is no deceleration, so only capillary head is available. From a 20 µm screen pore (ASSUMED): 12.6 kPa (DERIVED).

## 3. Less-is-more ladder

| Rung | Option | Result | Verdict | Label |
| --- | --- | --- | --- | --- |
| 1 | Segregated liquid zone in the existing bore (groove or corner fillet) | The liquid stays exposed to the vapour core; exit j\_G\* 15–17 versus 0.49–1.0; the core area needed is 15–17× the present 58.1 mm² | FAIL | DERIVED |
| 2 | Internal artery in each hoop | Liquid pressure drop OK for a 4.0 mm artery (4.2× at 1 g), but it takes 29% of the vapour core; the hp-sonic bank rises from 837 °C to 875 °C, past the 845 °C limit; keeping the core needs a 9.8 mm hoop ID, about +1.2 t | FAIL on vapour transport | DERIVED |
| 3 | External liquid return lines inside the mould line | 20 lines × 20 mm ID, 14.1 m each; see Section 4 | **PASS: current baseline** | DERIVED |
| 4 | Partial wick on the windward arc | Wick pressure drop thousands of kPa against a 5–13 kPa capillary head | FAIL | DERIVED |

The paper's 1.05 t wick (DERIVED) stays out of the baseline.

## 4. Current baseline: 20 external liquid return lines

| Item | Value | Label |
| --- | --- | --- |
| Lines | 20 external liquid return lines, 20 mm ID × 14.1 m each, routed inside the mould line, from the leeward bank/headers back to the hoop bottoms | Routing ASSUMED, not drawn |
| Mass | +0.14 t (73 kg steel + 67 kg sodium) | DERIVED |
| Liquid pressure drop | 6.02 kPa | DERIVED |
| 1 g entry margin | 10.5× (driving head 63 kPa); one line lost (N−1) 9.6× | DERIVED; 1 g ASSUMED |
| Zero-g capillary margin | 2.1× (12.6 kPa from a 20 µm screen pore); N−1 1.9× | DERIVED; pore ASSUMED |
| Liquid demand | 5.4 kg/s total at 1.33×; windward sodium inventory about 103 kg; dryout without return about 19 s | DERIVED |

**Count sweep** (DERIVED): 10 × 20 mm: 1 g 3.1×, zero-g 0.6×, 70 kg. 20 × 20 mm: 10.5× / 2.1×, 140 kg. 20 × 15 mm: 2.7× / 0.5×, 93 kg. 40 × 15 mm: 9.0× / 1.8×, 186 kg. 40 × 12 mm: 3.1× / 0.6×, 138 kg. Twenty 20 mm lines are the lightest option that passes at zero-g, with a zero-g margin of 2.1× (DERIVED).

## 5. Cost bottom line

COST BOTTOM LINE

20 return lines: +0.14 t; payload penalty about $14–28k per flight at the record's $100–200k/t (ASSUMED). Hardware cost of the lines is not priced. System mass, current baseline (Rev 2.22): 17.34–20.64 t (DERIVED); the earlier-revision figure was 17.2–20.5 t; the 8.7 mm bore reserve (+0.13 t) is not included.

## 6. Open questions

1. Line routing and tie-ins to the hoop bottoms and leeward headers: not drawn (ASSUMED).
2. Screen pore size, 20 µm (ASSUMED): source from published data, which may firm up the zero-g margin.
3. Zero-g one-line-lost margin is 1.9× (DERIVED; pore ASSUMED). No required margin is recorded, so PASS or FAIL on this margin is UNKNOWN: check whether a 21st line is needed.
4. Deceleration direction relative to the hoop planes (ASSUMED alignment): check from the published entry attitude.
5. No liquid-metal counterflow data found for the flooding criteria.

## 7. Sources

- Master Record Rev 2.22, 8 Dec 2026.
- scht-entrain/: entrain.py, entrain\_out.txt, liquid\_return.py, lr2–lr4.py, liquid\_return\_out.txt.
- Wallis, G. B. (1969), One-dimensional Two-phase Flow (flooding correlation).
- Kutateladze, S. S., counter-current flow limitation criterion (Ku = 3.2).
- Busse, C. A., and Kemme-type entrainment limit (We = 1), heat-pipe literature.
- DLR HiSST-2022 (70° angle of attack).

Ship Station — Sodium Chill Hull Study 4: Counterflow entrainment and liquid return · Study Rev 1.1 · CONCEPT — not SpaceX hardware · Independent concept. Not affiliated with SpaceX.
