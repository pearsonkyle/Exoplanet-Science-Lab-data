# TIC 279401253

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 279401253 | 4 | 30 min, 2 min | 40,018 | 2458411 to 2461345 |

## TIC 279401253 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | 1 | 5.02 | 0.09608 +0.00289 −0.00291 | 89.61 +0.17 −0.11 | 0.314 +0.091 −0.139 | 74.79 +0.91 −0.89 | 5.652 +0.144 −0.148 | 9231 +564 −550 | ok, 1 window |

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (10 velocities: HARPS post-2015, 5; HARPS15 · DRS 3.3.6 · DACE, 5; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 456 m/s, mass < 9.375 M Jup (95%), e held. The catalogue: K 302 m/s, 6.14 M Jup, e 0.448.

![TIC 279401253 b folded, TESS](figures/TIC_279401253_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 279401253 b subtracted; 39,597 points over 2934.25 d, white noise 1975 ppm; periods 0.5 to 56.752 d; the periodogram's noise floor is SNR 10.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.51691 d | 7809 | 4.74 | 40.62 | 1 | alias (1 transit with data; odd/even depths differ by 18.3σ (293 and 7812 ppm): an eclipsing binary at 43.0338 d?) |
| 17.1619 d | 7789 | 4.77 | 40.61 | 1 |  (1 transit with data) |
| 17.58342 d | 7730 | 4.8 | 40.46 | 1 |  (1 transit with data; odd/even depths differ by 23.1σ (471 and 7754 ppm): an eclipsing binary at 35.1668 d?) |
| 30.00221 d | 4315 | 4.8 | 32.05 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 96, 18.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 25.3σ; odd/even depths differ by 25.3σ (936 and 7756 ppm): an eclipsing binary at 60.0044 d?) |
| 17.88291 d | 4400 | 4.83 | 31 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 163, -19.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

