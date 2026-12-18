# NGTS-10

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 37348844 | 5 | 2 min | 82,211 | 2460666 to 2461345 |

## NGTS-10 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 157 | folded (SNR 39.3) | — | 0.52381 +0.17956 −0.23379 | 72.79 +3.42 −2.15 | 1.294 +0.200 −0.276 | 4.40 +0.14 −0.16 | 1.126 +0.034 −0.030 | 274377 +220349 −190264 | ok, 155 windows |

TESS: too shallow to time transit by transit; all 211 transits folded at one period: T0 2461005.90906 ± 0.000682, P 0.7668936 ± 0.00000267 d, 23200 ppm in the fold.

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (9 velocities: HARPS15 EGGS · DRS 3.3.6, 9; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 19380 m/s, mass < 76.08 M Jup (95%), e held. The catalogue: K 594.9 m/s, 2.162 M Jup, e 0.

![NGTS-10 b folded, TESS](figures/NGTS-10_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** NGTS-10 b subtracted; 81,206 points over 679.066 d, white noise 27570 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.77. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 47.38027 d | 13810 | 7.77 | 8.998 | 2 | candidate (single event: one transit carries 56% of the SNR²) |
| 68.03582 d | 34640 | 1.69 | 8.149 | 2 | alias (single event: one transit carries 72% of the SNR²) |
| 54.42866 d | 34640 | 1.69 | 8.149 | 2 | alias (single event: one transit carries 72% of the SNR²) |
| 14.29661 d | 13210 | 1.16 | 6.867 | 8 | alias (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 25, 5.4σ; another planet's transit or a gap's edge?)) |
| 28.72778 d | 14410 | 5.65 | 6.055 | 1 |  (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

