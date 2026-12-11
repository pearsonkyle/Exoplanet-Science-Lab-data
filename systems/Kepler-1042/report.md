# Kepler-1042

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121734006 | 2 | 2 min | 34,487 | 2460480 to 2460533 |
| Kepler | kplr004736569 | 14 | 29 min | 54,966 | 2455185 to 2456424 |

## Kepler-1042 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.39) | — | — | — | — | — | — | — | not run |
| Kepler | 116 | folded (SNR 31.3) | — | 0.02562 +0.00058 −0.00061 | 89.49 +0.34 −0.40 | 0.224 +0.153 −0.147 | 24.83 +0.74 −1.12 | 3.104 +0.064 −0.042 | 657 +30 −31 | ok, 111 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.39; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 122 transits folded at one period: T0 2455806.86746 ± 0.00266, P 10.1319773 ± 0.0000753 d, 665 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1042 b folded, Kepler](figures/Kepler-1042_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1042 b subtracted; 34,282 points over 53.2489 d, white noise 54520 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.40748 d | 53240 | 0.487 | 6.034 | 3 | candidate |
| 9.500215 d | 21160 | 1.66 | 5.748 | 6 | unstable (single event: one transit carries 53% of the SNR²) |
| 0.7632843 d | 11780 | 0.375 | 5.443 | 66 | candidate |
| 8.906007 d | 19640 | 1.38 | 5.273 | 6 | candidate (single event: one transit carries 56% of the SNR²) |
| 8.461134 d | 19650 | 1.35 | 5.232 | 6 | candidate (single event: one transit carries 56% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1042 b subtracted; 54,757 points over 1238.54 d, white noise 492.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.26517 d | 328.1 | 7.11 | 16.6 | 56 | residue (inconsistent depths: χ²/dof 3.7) |
| 40.52914 d | 380.6 | 7.17 | 13.99 | 29 | residue (inconsistent depths: χ²/dof 2.8; secondary eclipse at phase 0.500, 69% of the transit's depth (SNR 9.2): a companion that bright is a star (eclipsing binary)) |
| 60.79521 d | 362.5 | 7.25 | 11.13 | 20 | residue (inconsistent depths: χ²/dof 4.4; secondary eclipse at phase 0.334, 94% of the transit's depth (SNR 9.8): a companion that bright is a star (eclipsing binary)) |
| 81.05052 d | 445 | 6.23 | 10.73 | 14 | residue (inconsistent depths: χ²/dof 3.6; secondary eclipse at phase 0.500, 76% of the transit's depth (SNR 8.3): a companion that bright is a star (eclipsing binary)) |
| 6.755048 d | 113.9 | 6.9 | 9.802 | 169 | residue (inconsistent depths: χ²/dof 3.0) |

![Periodogram, Kepler](figures/residual_kepler.svg)

