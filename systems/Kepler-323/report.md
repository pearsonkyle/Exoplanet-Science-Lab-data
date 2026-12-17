# Kepler-323

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137150039 | 6 | 30 min, 10 min, 2 min | 32,381 | 2458683 to 2460340 |
| Kepler | kplr002989404 | 18 | 29 min | 65,263 | 2454954 to 2456424 |

## Kepler-323 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 82 | not recovered (fold SNR 2.86) | — | — | — | — | — | — | — | not run |
| Kepler | 811 | folded (SNR 65.3) | — | 0.01041 +0.00014 −0.00011 | 88.77 +0.88 −1.18 | 0.111 +0.103 −0.079 | 5.18 +0.08 −0.09 | 2.493 +0.036 −0.031 | 108 +3 −2 | ok, 745 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.86; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 862 transits folded at one period: T0 2455689.05383 ± 0.00213, P 1.6783280 ± 0.00000841 d, 125 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (48 velocities: HARPN HARPN · DRS 3.3.12, 48; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 5.061 m/s, mass < 0.02897 M Jup (95%), e 0.112 +0.153 −0.080 (consistent with zero: under 0.489 at 95%). The catalogue: K 2.1 m/s, 0.01227077 M Jup, e 0.095. Also fitted as velocity signals: Kepler-323 c (K 1.6 m/s).

![Kepler-323 b folded, Kepler](figures/Kepler-323_b_kepler_fold.svg)

## Kepler-323 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 43 | not recovered (fold SNR 3.86) | — | — | — | — | — | — | — | not run |
| Kepler | 380 | folded (SNR 66.8) | — | 0.01216 +0.00015 −0.00015 | 89.24 +0.52 −0.77 | 0.116 +0.112 −0.079 | 8.68 +0.11 −0.17 | 3.142 +0.036 −0.028 | 148 +4 −4 | ok, 372 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.86; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 409 transits folded at one period: T0 2455689.06780 ± 0.00276, P 3.5538278 ± 0.0000231 d, 160 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (46 velocities: HARPN HARPN · DRS 3.3.12, 46; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 4.664 m/s, mass < 0.0306 M Jup (95%), e 0.210 +0.326 −0.154 (consistent with zero: under 0.692 at 95%). The catalogue: K 2.8 m/s, 0.02139519 M Jup, e 0.095. Also fitted as velocity signals: Kepler-323 b (K 2.4 m/s).

![Kepler-323 c folded, Kepler](figures/Kepler-323_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-323 b, Kepler-323 c subtracted; 32,212 points over 1656.14 d, white noise 2057 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 5.91. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.25824 d | 3225 | 1.65 | 6.364 | 3 | alias (single event: one transit carries 52% of the SNR²) |
| 9.596122 d | 667.9 | 4.01 | 5.684 | 17 | candidate |
| 1.009375 d | 414.3 | 1.21 | 5.579 | 133 | alias |
| 13.25634 d | 1467 | 1.54 | 5.561 | 9 | candidate |
| 2.356834 d | 758.5 | 0.624 | 4.925 | 56 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-323 b, Kepler-323 c subtracted; 65,050 points over 1470.42 d, white noise 99.57 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.69669 d | 29.11 | 4.87 | 5.606 | 48 | candidate |
| 1.413256 d | 21.57 | 0.4 | 5.231 | 0 |  (0 transits with data) |
| 16.78324 d | 16.8 | 7.5 | 5.168 | 79 | alias |
| 1.244405 d | 14.2 | 0.728 | 4.919 | 0 |  (0 transits with data) |
| 0.5367934 d | 14.31 | 0.294 | 4.819 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

