# Kepler-1765

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273773509 | 2 | 2 min | 36,548 | 2460507 to 2460559 |
| Kepler | kplr007386827 | 17 | 29 min | 64,796 | 2454965 to 2456424 |

## Kepler-1765 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.2) | — | — | — | — | — | — | — | not run |
| Kepler | 128 | folded (SNR 42) | — | 0.02375 +0.00052 −0.00053 | 88.52 +0.25 −0.23 | 0.592 +0.058 −0.073 | 22.97 +1.34 −1.26 | 2.891 +0.049 −0.041 | 564 +25 −25 | ok, 127 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.2; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 140 transits folded at one period: T0 2455689.65324 ± 0.00248, P 10.4188879 ± 0.0000613 d, 536 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1765 b folded, Kepler](figures/Kepler-1765_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1765 b subtracted; 36,396 points over 52.6541 d, white noise 25160 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.99. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7548537 d | 6091 | 0.344 | 5.656 | 68 | candidate |
| 0.522606 d | 4209 | 0.407 | 5.069 | 96 | candidate |
| 4.88072 d | 10340 | 0.7 | 5.005 | 9 | candidate |
| 2.662996 d | 6573 | 0.84 | 4.93 | 18 | candidate |
| 5.917418 d | 11130 | 0.576 | 4.888 | 9 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1765 b subtracted; 64,553 points over 1459.45 d, white noise 303.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.53256 d | 282 | 2.68 | 7.311 | 15 | candidate (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 10, 9.5σ; another planet's transit or a gap's edge?)) |
| 8.031233 d | 57.16 | 3.94 | 6.021 | 163 | candidate (inconsistent depths: χ²/dof 2.1) |
| 9.172414 d | 77.52 | 2.24 | 5.745 | 146 | candidate |
| 3.708559 d | 73.09 | 1.07 | 5.71 | 62 | alias |
| 6.990978 d | 70.21 | 2.05 | 5.483 | 178 | alias (one transit deviates (epoch 138, 4.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

