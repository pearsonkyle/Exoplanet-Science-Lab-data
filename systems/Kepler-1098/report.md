# Kepler-1098

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271763415 | 3 | 2 min | 56,157 | 2459391 to 2460559 |
| Kepler | kplr007620413 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1098 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 33 | not recovered (fold SNR 2.72) | — | — | — | — | — | — | — | not run |
| Kepler | 533 | folded (SNR 21.8) | — | 0.01092 +0.00032 −0.00029 | 88.35 +1.14 −1.69 | 0.191 +0.176 −0.131 | 6.53 +0.28 −0.31 | 2.945 +0.078 −0.115 | 119 +7 −6 | ok, 512 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.72; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 566 transits folded at one period: T0 2455695.54191 ± 0.00245, P 2.5430633 ± 0.0000148 d, 119 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1098 b folded, Kepler](figures/Kepler-1098_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1098 b subtracted; 55,958 points over 1168.55 d, white noise 21660 ppm; periods 0.5 to 51.353 d; the periodogram's noise floor is SNR 4.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5689952 d | 4004 | 0.378 | 6.404 | 138 | candidate |
| 1.323898 d | 5144 | 0.459 | 6.073 | 62 | candidate |
| 21.03236 d | 11150 | 1.53 | 6.038 | 4 | candidate |
| 0.593878 d | 3298 | 0.514 | 5.971 | 131 | candidate |
| 2.048486 d | 6674 | 0.439 | 5.838 | 36 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1098 b subtracted; 64,579 points over 1459.45 d, white noise 265.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.665207 d | 49.03 | 3.03 | 7.71 | 363 | threshold |
| 1.83259 d | 29.05 | 2.76 | 6.186 | 732 | alias (odd/even depths differ by 4.2σ; odd/even depths differ by 4.3σ (50 and 10 ppm): an eclipsing binary at 3.6652 d?) |
| 7.330368 d | 53.24 | 3.27 | 6.121 | 180 | alias |
| 86.56088 d | 232.4 | 1.54 | 5.625 | 17 | candidate |
| 1.247821 d | 58.66 | 0.371 | 5.551 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

