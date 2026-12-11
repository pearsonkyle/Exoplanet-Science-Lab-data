# Kepler-1041

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27007509 | 5 | 2 min | 83,683 | 2460313 to 2460584 |
| Kepler | kplr011614617 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1041 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 4.02) | — | — | — | — | — | — | — | not run |
| Kepler | 55 | folded (SNR 27.2) | — | 0.01761 +0.00048 −0.00041 | 89.57 +0.30 −0.45 | 0.224 +0.202 −0.156 | 29.78 +1.02 −1.91 | 6.264 +0.125 −0.127 | 310 +17 −14 | ok, 54 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.02; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 59 transits folded at one period: T0 2455693.04028 ± 0.00548, P 24.7577545 ± 0.000322 d, 313 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1041 b folded, Kepler](figures/Kepler-1041_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1041 b subtracted; 83,225 points over 271.472 d, white noise 14290 ppm; periods 0.5 to 79.195 d; the periodogram's noise floor is SNR 4.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.5176 d | 3308 | 6.38 | 6.058 | 4 | candidate (single event: one transit carries 55% of the SNR²) |
| 11.50998 d | 4976 | 0.982 | 5.787 | 11 | candidate |
| 8.247985 d | 4205 | 0.838 | 5.566 | 16 | residue |
| 15.29194 d | 3371 | 2.2 | 5.376 | 9 | candidate |
| 18.99512 d | 4758 | 1.71 | 5.346 | 6 | alias (single event: one transit carries 62% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1041 b subtracted; 64,557 points over 1459.45 d, white noise 265.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 39.77684 d | 135.6 | 2.38 | 5.959 | 36 | candidate |
| 7.4586 d | 69.32 | 1.62 | 5.627 | 176 | candidate |
| 3.980621 d | 57.87 | 1.2 | 5.539 | 147 | candidate |
| 1.044557 d | 41.94 | 0.58 | 5.436 | 0 |  (0 transits with data) |
| 17.48801 d | 96.83 | 1.74 | 5.393 | 77 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

