# Kepler-1140

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123359347 | 9 | 2 min | 150,775 | 2459391 to 2460559 |
| Kepler | kplr009992325 | 9 | 29 min | 33,297 | 2454965 to 2456424 |

## Kepler-1140 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.32) | — | — | — | — | — | — | — | not run |
| Kepler | 29 | folded (SNR 15.8) | — | 0.03329 +0.00220 −0.00196 | 88.86 +0.08 −0.08 | 0.873 +0.022 −0.025 | 43.89 +2.47 −2.22 | 2.314 +0.109 −0.109 | 1108 +151 −127 | ok, 16 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.32; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 34 transits folded at one period: T0 2455703.79376 ± 0.00187, P 24.0864155 ± 0.000107 d, 860 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1140 b folded, Kepler](figures/Kepler-1140_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1140 b subtracted; 150,126 points over 1168.55 d, white noise 25970 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 54.65669 d | 12220 | 2.88 | 7.729 | 4 | candidate (single event: one transit carries 56% of the SNR²; odd/even depths differ by 3.1σ (20996 and 9595 ppm): an eclipsing binary at 109.3134 d?) |
| 58.97626 d | 11650 | 2.65 | 7.12 | 4 | candidate (single event: one transit carries 62% of the SNR²) |
| 89.54022 d | 15390 | 2.65 | 6.897 | 2 | candidate (single event: one transit carries 75% of the SNR²) |
| 82.56112 d | 14910 | 2.88 | 6.674 | 3 | candidate (single event: one transit carries 81% of the SNR²) |
| 79.58898 d | 13190 | 2.39 | 6.658 | 3 | alias (single event: one transit carries 69% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1140 b subtracted; 33,185 points over 1459.45 d, white noise 548.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.74. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 44.40246 d | 823 | 0.536 | 5.358 | 0 |  (0 transits with data) |
| 95.83431 d | 736.5 | 1.36 | 5.097 | 5 | candidate |
| 12.46587 d | 406.9 | 0.501 | 4.898 | 0 |  (0 transits with data) |
| 7.151653 d | 410.5 | 0.269 | 4.849 | 0 |  (0 transits with data) |
| 14.13509 d | 434.2 | 0.409 | 4.546 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

