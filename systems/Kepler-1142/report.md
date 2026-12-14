# Kepler-1142

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63366291 | 4 | 2 min | 73,887 | 2460313 to 2460559 |
| Kepler | kplr008168187 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1142 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.8) | — | — | — | — | — | — | — | not run |
| Kepler | 76 | folded (SNR 12.2) | — | 0.01001 +0.00037 −0.00038 | 89.66 +0.24 −0.40 | 0.113 +0.126 −0.078 | 18.98 +0.88 −0.80 | 7.347 +0.289 −0.340 | 100 +7 −7 | ok, 76 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.8; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 80 transits folded at one period: T0 2455689.69494 ± 0.0067, P 18.3024783 ± 0.000291 d, 90.4 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1142 b folded, Kepler](figures/Kepler-1142_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1142 b subtracted; 73,538 points over 246.344 d, white noise 12980 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.63168 d | 5105 | 1.57 | 5.747 | 6 | candidate |
| 14.76817 d | 6424 | 1.08 | 5.661 | 6 | candidate |
| 17.40205 d | 6034 | 1.32 | 5.533 | 5 | unstable |
| 4.981425 d | 2374 | 2.12 | 5.51 | 20 | candidate |
| 12.25126 d | 4757 | 1.42 | 5.371 | 7 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1142 b subtracted; 64,572 points over 1459.45 d, white noise 227.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 35.50752 d | 79.62 | 4.95 | 6.198 | 39 | candidate |
| 10.75795 d | 91.36 | 1.06 | 5.837 | 16 | candidate |
| 11.58615 d | 55.14 | 2.85 | 5.531 | 115 | candidate |
| 11.19571 d | 75.68 | 1.43 | 5.484 | 106 | candidate |
| 6.851305 d | 54.77 | 1.67 | 5.459 | 185 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

