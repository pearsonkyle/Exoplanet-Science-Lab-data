# Kepler-1401

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121272493 | 2 | 2 min | 32,780 | 2460480 to 2460533 |
| Kepler | kplr005520547 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1401 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.9) | — | — | — | — | — | — | — | not run |
| Kepler | 121 | folded (SNR 14.6) | — | 0.01325 +0.00059 −0.00052 | 88.94 +0.72 −0.83 | 0.373 +0.208 −0.248 | 19.83 +1.33 −2.33 | 4.064 +0.150 −0.171 | 176 +16 −13 | ok, 120 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.9; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 130 transits folded at one period: T0 2455698.55075 ± 0.00337, P 11.2007210 ± 0.0000896 d, 165 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1401 b folded, Kepler](figures/Kepler-1401_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1401 b subtracted; 32,543 points over 53.2489 d, white noise 24960 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.716445 d | 10800 | 0.698 | 6.521 | 14 | alias |
| 15.72443 d | 14200 | 1.13 | 5.734 | 4 | candidate |
| 0.5018292 d | 4850 | 0.367 | 5.427 | 91 | candidate |
| 7.866101 d | 11110 | 0.883 | 5.334 | 7 | candidate |
| 1.653599 d | 5457 | 0.909 | 5.299 | 28 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1401 b subtracted; 64,552 points over 1459.45 d, white noise 309.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.430709 d | 143.4 | 0.667 | 5.67 | 0 |  (0 transits with data) |
| 3.053124 d | 57.42 | 1.12 | 5.184 | 116 | candidate |
| 3.777498 d | 71.3 | 0.899 | 5.155 | 0 |  (0 transits with data) |
| 8.800863 d | 84.56 | 1.46 | 5.111 | 144 | candidate |
| 1.78359 d | 64.62 | 0.505 | 5.081 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

