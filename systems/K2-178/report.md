# K2-178

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26078330 | 5 | 2 min | 74,201 | 2459448 to 2460259 |
| K2 | ktwo210965800 | 1 | 29 min | 3,001 | 2457062 to 2457132 |

## K2-178 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | folded (SNR 11.9) | — | 0.03653 +0.00243 −0.00195 | 88.98 +0.65 −0.69 | 0.360 +0.217 −0.231 | 19.74 +0.80 −0.69 | 3.270 +0.201 −0.349 | 1335 +183 −139 | ok, 10 windows |
| K2 | 8 | not recovered (fold SNR 5.43) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit; all 15 transits folded at one period: T0 2459853.94867 ± 0.00264, P 8.7547080 ± 0.0000985 d, 1410 ppm in the fold.

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.43; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

![K2-178 b folded, TESS](figures/K2-178_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-178 b subtracted; 73,926 points over 811.681 d, white noise 2542 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 5.1. Listed: 67.27364 d (3205 ppm, SNR 12.08, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 56.92396 d | 3222 | 3.5 | 12.09 | 2 | alias (single event: one transit carries 52% of the SNR²) |
| 49.3341 d | 3220 | 3.5 | 12.08 | 2 | alias (single event: one transit carries 51% of the SNR²) |
| 67.27364 d | 3205 | 3.5 | 12.08 | 2 | candidate (single event: one transit carries 52% of the SNR²) |
| 61.6675 d | 3202 | 3.5 | 12.07 | 2 | alias (single event: one transit carries 52% of the SNR²) |
| 52.85786 d | 3202 | 3.5 | 12.07 | 2 | alias (single event: one transit carries 52% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-178 b subtracted; 2,906 points over 70.1625 d, white noise 139.5 ppm; periods 0.5 to 35.081 d; the periodogram's noise floor is SNR 4.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.749954 d | 1208 | 3.42 | 10.16 | 8 | residue (one transit deviates (epoch 2, -3.3σ; another planet's transit or a gap's edge?)) |
| 11.10664 d | 1254 | 3.81 | 8.334 | 5 | alias (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 15.4; odd/even depths differ by 6.8σ; odd/even depths differ by 5.5σ (224 and 2046 ppm): an eclipsing binary at 22.2133 d?) |
| 13.4587 d | 1287 | 3.56 | 8.144 | 5 | alias (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 2, 5.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.2σ; odd/even depths differ by 4.8σ (355 and 1974 ppm): an eclipsing binary at 26.9174 d?) |
| 7.951148 d | 1240 | 1.35 | 7.961 | 5 | unstable (one transit deviates (epoch 7, 4.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 5.9σ (2183 and 356 ppm): an eclipsing binary at 15.9023 d?) |
| 4.267067 d | 523.1 | 7.29 | 7.846 | 17 | candidate (one transit deviates (epoch 7, 3.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, K2](figures/residual_k2.svg)

