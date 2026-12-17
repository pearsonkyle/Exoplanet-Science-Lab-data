# Kepler-791

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138303317 | 1 | 2 min | 18,787 | 2460313 to 2460340 |
| Kepler | kplr003962357 | 14 | 29 min | 51,817 | 2454965 to 2456424 |

## Kepler-791 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 1.94) | — | — | — | — | — | — | — | not run |
| Kepler | 76 | folded (SNR 23.1) | — | 0.01571 +0.00038 −0.00040 | 89.64 +0.24 −0.43 | 0.121 +0.138 −0.083 | 19.32 +0.69 −0.95 | 5.746 +0.309 −0.152 | 247 +12 −12 | ok, 76 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.94; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 84 transits folded at one period: T0 2455694.81036 ± 0.00489, P 14.5539177 ± 0.000169 d, 252 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-791 b folded, Kepler](figures/Kepler-791_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-791 b subtracted; 18,707 points over 26.6622 d, white noise 22800 ppm; periods 0.5 to 13.331 d; the periodogram's noise floor is SNR 2.98. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.673491 d | 6324 | 0.461 | 5.63 | 38 | candidate |
| 0.790677 d | 5579 | 0.674 | 5.524 | 33 | candidate |
| 9.23744 d | 13600 | 1.18 | 5.457 | 3 | candidate (single event: one transit carries 52% of the SNR²) |
| 2.344885 d | 8031 | 0.816 | 5.05 | 11 | candidate |
| 1.7069 d | 7390 | 0.665 | 4.972 | 15 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-791 b subtracted; 51,650 points over 1459.45 d, white noise 279.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.494199 d | 72.66 | 2.21 | 5.807 | 144 | candidate |
| 0.8593144 d | 66.2 | 0.293 | 5.703 | 0 |  (0 transits with data) |
| 3.552608 d | 63.45 | 1.2 | 5.389 | 132 | candidate |
| 2.692279 d | 48.97 | 1.35 | 5.11 | 296 | alias |
| 0.7192568 d | 32.47 | 0.755 | 4.869 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

