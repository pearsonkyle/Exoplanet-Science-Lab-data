# Kepler-1501

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159216808 | 9 | 30 min, 10 min, 2 min | 87,288 | 2458683 to 2460559 |
| Kepler | kplr006599975 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1501 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 2.42) | — | — | — | — | — | — | — | not run |
| Kepler | 94 | folded (SNR 14.1) | — | 0.00913 +0.00031 −0.00033 | 89.52 +0.34 −0.42 | 0.195 +0.164 −0.138 | 23.52 +0.75 −0.86 | 4.652 +0.108 −0.137 | 83 +6 −6 | ok, 94 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.42; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 100 transits folded at one period: T0 2455687.30945 ± 0.00397, P 14.5566314 ± 0.000137 d, 80.8 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1501 b folded, Kepler](figures/Kepler-1501_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1501 b subtracted; 86,799 points over 1875.84 d, white noise 5648 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.59. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.83212 d | 7346 | 2.24 | 6.061 | 2 | candidate (single event: one transit carries 60% of the SNR²) |
| 15.4476 d | 1677 | 3.55 | 5.462 | 14 | unstable |
| 21.08887 d | 4316 | 0.583 | 5.33 | 10 | candidate |
| 10.55166 d | 2420 | 1.03 | 4.952 | 17 | candidate |
| 6.518024 d | 1526 | 1.38 | 4.74 | 33 | candidate (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 174, 6.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1501 b subtracted; 64,579 points over 1459.45 d, white noise 147.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.06261 d | 107.4 | 2.99 | 6.108 | 15 | candidate |
| 45.43091 d | 85.13 | 2.16 | 5.851 | 31 | candidate |
| 3.633534 d | 30.89 | 1.24 | 5.568 | 185 | alias |
| 12.45662 d | 60.74 | 1.09 | 5.564 | 23 | candidate |
| 10.78934 d | 45.7 | 1.64 | 5.388 | 117 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

