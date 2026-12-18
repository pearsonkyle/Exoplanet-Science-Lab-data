# Kepler-878

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164892142 | 3 | 2 min | 46,077 | 2460480 to 2460559 |
| Kepler | kplr009818462 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-878 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.32) | — | — | — | — | — | — | — | not run |
| Kepler | 49 | folded (SNR 27.2) | — | 0.02102 +0.00064 −0.00062 | 89.38 +0.18 −0.14 | 0.481 +0.089 −0.120 | 45.10 +2.61 −2.37 | 3.955 +0.113 −0.112 | 442 +27 −26 | ok, 49 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.32; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 56 transits folded at one period: T0 2455689.62493 ± 0.00351, P 25.9420895 ± 0.000216 d, 426 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-878 b folded, Kepler](figures/Kepler-878_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-878 b subtracted; 45,824 points over 79.3177 d, white noise 16950 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.89471 d | 16610 | 1.31 | 6.784 | 2 | residue (single event: one transit carries 57% of the SNR²) |
| 14.02826 d | 13700 | 0.585 | 6.742 | 5 | candidate (single event: one transit carries 62% of the SNR²) |
| 13.45569 d | 17480 | 0.531 | 6.31 | 3 | candidate (single event: one transit carries 71% of the SNR²) |
| 22.73109 d | 16080 | 0.583 | 6.032 | 3 | candidate (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 0, 2.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ) |
| 31.43089 d | 12290 | 1.4 | 5.929 | 2 | candidate (single event: one transit carries 52% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-878 b subtracted; 64,566 points over 1459.45 d, white noise 275.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.21967 d | 153.1 | 0.886 | 7.374 | 0 | threshold (0 transits with data) |
| 5.109846 d | 104.1 | 0.861 | 7.008 | 0 |  (0 transits with data) |
| 65.26908 d | 153.7 | 3.28 | 5.919 | 22 | candidate |
| 7.898725 d | 79.36 | 1.62 | 5.772 | 161 | candidate (one transit deviates (epoch 171, 4.1σ; another planet's transit or a gap's edge?)) |
| 14.9244 d | 83.52 | 2.67 | 5.727 | 88 | candidate (one transit deviates (epoch 56, 5.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

