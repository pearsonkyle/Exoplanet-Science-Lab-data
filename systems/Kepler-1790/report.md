# Kepler-1790

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271164778 | 4 | 2 min | 72,133 | 2460313 to 2460559 |
| Kepler | kplr009472000 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1790 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.04) | — | — | — | — | — | — | — | not run |
| Kepler | 41 | folded (SNR 24.1) | — | 0.02090 +0.00080 −0.00079 | 88.31 +0.10 −0.10 | 0.906 +0.010 −0.012 | 30.74 +1.44 −1.34 | 3.700 +0.100 −0.098 | 437 +34 −32 | ok, 40 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.04; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 46 transits folded at one period: T0 2455683.56963 ± 0.00295, P 31.5888996 ± 0.000221 d, 311 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1790 b folded, Kepler](figures/Kepler-1790_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1790 b subtracted; 71,765 points over 246.344 d, white noise 12560 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.45428 d | 4983 | 1.77 | 6.901 | 7 | candidate |
| 12.81124 d | 3295 | 3.14 | 6.09 | 7 | candidate |
| 17.48025 d | 3270 | 3.17 | 5.604 | 6 | candidate (single event: one transit carries 52% of the SNR²) |
| 8.07361 d | 5349 | 0.515 | 5.555 | 14 | alias (odd/even depths differ by 3.4σ; odd/even depths differ by 3.2σ (1944 and 8164 ppm): an eclipsing binary at 16.1472 d?) |
| 20.37684 d | 2565 | 7.42 | 5.544 | 5 | alias (single event: one transit carries 61% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1790 b subtracted; 64,594 points over 1459.45 d, white noise 187.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.42463 d | 78.35 | 1.18 | 5.955 | 38 | candidate |
| 9.003517 d | 47.97 | 2.02 | 5.521 | 146 | candidate |
| 4.963635 d | 40.57 | 1.4 | 5.246 | 221 | candidate |
| 4.911977 d | 31.24 | 2.28 | 5.213 | 273 | candidate |
| 5.957244 d | 47.29 | 1.23 | 5.179 | 92 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

