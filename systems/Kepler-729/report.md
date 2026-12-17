# Kepler-729

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158269049 | 3 | 2 min | 46,161 | 2460480 to 2460559 |
| Kepler | kplr009077124 | 16 | 29 min | 63,168 | 2455003 to 2456424 |

## Kepler-729 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | not recovered (fold SNR 3.69) | — | — | — | — | — | — | — | not run |
| Kepler | 412 | folded (SNR 120) | — | 0.03545 +0.00078 −0.00082 | 84.37 +1.06 −0.78 | 0.582 +0.054 −0.082 | 5.94 +0.35 −0.24 | 3.514 +0.030 −0.034 | 1257 +56 −58 | ok, 405 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.69; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 444 transits folded at one period: T0 2455713.22894 ± 0.00287, P 3.1663524 ± 0.0000221 d, 1280 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-729 b folded, Kepler](figures/Kepler-729_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-729 b subtracted; 45,908 points over 79.3178 d, white noise 42090 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.73. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.19117 d | 76650 | 2.71 | 14.19 | 1 | threshold (1 transit with data) |
| 15.77492 d | 33630 | 3.33 | 10.78 | 3 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 0, 7.1σ; another planet's transit or a gap's edge?)) |
| 22.09554 d | 33320 | 2.57 | 10.16 | 3 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 0, 7.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.2σ; odd/even depths differ by 5.4σ (8951 and 47245 ppm): an eclipsing binary at 44.1911 d?) |
| 7.364257 d | 15370 | 2.58 | 8.358 | 9 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 0, 11.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.3σ; odd/even depths differ by 4.9σ (6604 and 25597 ppm): an eclipsing binary at 14.7285 d?) |
| 5.816477 d | 10320 | 3.3 | 7.554 | 12 | candidate (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 1, 12.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.2σ (15240 and 3508 ppm): an eclipsing binary at 11.6330 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-729 b subtracted; 62,973 points over 1421.2 d, white noise 477.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 64.29437 d | 429.6 | 1.41 | 6.244 | 19 | alias (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 0, 5.2σ; another planet's transit or a gap's edge?)) |
| 1.306532 d | 68.52 | 0.927 | 5.435 | 0 |  (0 transits with data) |
| 2.671893 d | 89.54 | 0.923 | 4.941 | 0 |  (0 transits with data) |
| 2.894461 d | 73.25 | 1.42 | 4.832 | 381 | unstable |
| 0.6934299 d | 63.9 | 0.415 | 4.652 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

