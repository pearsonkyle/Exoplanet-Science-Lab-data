# Kepler-656

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158731243 | 3 | 2 min | 45,781 | 2460480 to 2460559 |
| Kepler | kplr010265898 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-656 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 50 | not recovered (fold SNR 3.47) | — | — | — | — | — | — | — | not run |
| Kepler | 1059 | folded (SNR 111) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.47; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1139 transits folded at one period: T0 2455694.03064 ± 0.00144, P 1.2602592 ± 0.0000043 d, 1010 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Kepler-656 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 2.33) | — | — | — | — | — | — | — | not run |
| Kepler | 258 | folded (SNR 10.7) | — | 0.01191 +0.00054 −0.00049 | 89.31 +0.47 −0.62 | 0.163 +0.150 −0.110 | 13.63 +0.51 −0.52 | 2.912 +0.134 −0.121 | 142 +13 −11 | ok, 254 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.33; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 275 transits folded at one period: T0 2455695.92804 ± 0.00275, P 5.2545024 ± 0.0000343 d, 135 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-656 c folded, Kepler](figures/Kepler-656_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-656 b, Kepler-656 c subtracted; 45,500 points over 79.318 d, white noise 27930 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.22. Listed: 38.64742 d (13320 ppm, SNR 7.501, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.64742 d | 13320 | 5.29 | 7.501 | 2 | candidate (single event: one transit carries 69% of the SNR²) |
| 1.799472 d | 6055 | 0.749 | 5.23 | 33 | candidate |
| 2.877982 d | 5234 | 1.44 | 5.166 | 22 | candidate |
| 0.7370883 d | 5117 | 0.356 | 5.018 | 86 | candidate |
| 0.8678492 d | 4664 | 0.483 | 4.967 | 75 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-656 b, Kepler-656 c subtracted; 64,630 points over 1459.45 d, white noise 439 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.295332 d | 116 | 1.55 | 8.427 | 395 | threshold |
| 6.590585 d | 135.5 | 1.45 | 6.723 | 187 | alias |
| 50.56378 d | 241.2 | 3.14 | 6.48 | 26 | candidate |
| 9.886367 d | 135.3 | 1.83 | 6.111 | 132 | alias |
| 1.647656 d | 54.28 | 1.46 | 5.419 | 767 | alias (inconsistent depths: χ²/dof 1.2; odd/even depths differ by 5.9σ; odd/even depths differ by 6.0σ (-2 and 118 ppm): an eclipsing binary at 3.2953 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

