# Kepler-234

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137318075 | 1 | 2 min | 17,079 | 2460313 to 2460340 |
| Kepler | kplr003342970 | 20 | 29 min, 59 s | 274,624 | 2454965 to 2456424 |

## Kepler-234 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.9) | — | — | — | — | — | — | — | not run |
| Kepler | 462 | folded (SNR 54.9) | — | 0.02573 +0.00050 −0.00047 | 88.56 +1.00 −1.31 | 0.169 +0.144 −0.116 | 6.65 +0.17 −0.21 | 3.151 +0.052 −0.069 | 662 +26 −24 | ok, 229 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.9; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 500 transits folded at one period: T0 2455694.46691 ± 0.0026, P 2.7115038 ± 0.0000168 d, 686 ppm in the fold.

Kepler fit: 229 of 458 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-234 b folded, Kepler](figures/Kepler-234_b_kepler_fold.svg)

## Kepler-234 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.02) | — | — | — | — | — | — | — | not run |
| Kepler | 169 | folded (SNR 43.3) | — | 0.02782 +0.00049 −0.00049 | 88.92 +0.69 −0.70 | 0.252 +0.144 −0.159 | 13.37 +0.42 −0.66 | 4.097 +0.067 −0.048 | 774 +27 −27 | ok, 167 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.02; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 190 transits folded at one period: T0 2455690.96232 ± 0.00351, P 7.2120354 ± 0.00006 d, 775 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-234 c folded, Kepler](figures/Kepler-234_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-234 b, Kepler-234 c subtracted; 16,971 points over 26.6623 d, white noise 43380 ppm; periods 0.5 to 13.331 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7589259 d | 17320 | 0.313 | 5.674 | 30 | candidate |
| 0.607029 d | 18770 | 0.208 | 5.633 | 38 | candidate |
| 1.824794 d | 16420 | 0.701 | 5.365 | 14 | alias |
| 1.203777 d | 15400 | 0.441 | 5.009 | 21 | candidate |
| 2.928139 d | 19490 | 0.696 | 4.899 | 8 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-234 b, Kepler-234 c subtracted; 273,925 points over 1459.45 d, white noise 621.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.923851 d | 214.8 | 0.536 | 6.053 | 37 | alias |
| 66.4528 d | 355.6 | 3.29 | 6.002 | 18 | alias |
| 3.3576 d | 150.1 | 0.792 | 5.531 | 43 | alias |
| 0.8269151 d | 109 | 0.349 | 5.405 | 181 | alias |
| 0.6156179 d | 94.29 | 0.345 | 5.391 | 247 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

