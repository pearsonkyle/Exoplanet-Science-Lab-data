# NGTS-21

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 441422655 | 2 | 2 min | 30,246 | 2460883 to 2461233 |

## NGTS-21 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 29 | folded (SNR 28.8) | — | 0.14963 +0.00397 −0.00378 | 88.08 +1.28 −1.20 | 0.221 +0.130 −0.146 | 6.63 +0.19 −0.21 | 2.008 +0.044 −0.043 | 22390 +1204 −1117 | ok, 29 windows |

TESS: too shallow to time transit by transit; all 34 transits folded at one period: T0 2461057.81185 ± 0.0015, P 1.5433897 ± 0.0000229 d, 24200 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (4 velocities: HARPS15 EGGS · DRS 3.3.6, 4): the amplitude is not measured: K < 15670 m/s, mass < 75.18 M Jup (95%), e held. The catalogue: K 506 m/s, 2.36 M Jup, e 0.

![NGTS-21 b folded, TESS](figures/NGTS-21_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** NGTS-21 b subtracted; 30,098 points over 349.522 d, white noise 23900 ppm; periods 0.5 to 32.207 d; the periodogram's noise floor is SNR 4.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.93289 d | 22120 | 2.58 | 8.163 | 2 | alias (single event: one transit carries 68% of the SNR²) |
| 29.38133 d | 21960 | 2.58 | 8.154 | 2 | candidate (single event: one transit carries 68% of the SNR²) |
| 17.95649 d | 19630 | 1.32 | 7.475 | 3 | alias (single event: one transit carries 55% of the SNR²) |
| 9.234543 d | 16260 | 0.919 | 7.217 | 6 | alias (one transit deviates (epoch 1, -2.4σ; another planet's transit or a gap's edge?)) |
| 6.16553 d | 7950 | 2.13 | 6.159 | 7 | candidate (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 0, 4.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

