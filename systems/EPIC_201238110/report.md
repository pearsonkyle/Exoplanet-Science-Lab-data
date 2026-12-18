# EPIC 201238110

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 35019000 | 1 | 2 min | 15,988 | 2459554 to 2459579 |
| K2 | ktwo201238110 | 1 | 29 min | 3,357 | 2456810 to 2456890 |

## EPIC 201238110 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.32) | — | — | — | — | — | — | — | not run |
| K2 | 3 | 2 | 13.4 | 0.06173 +0.00444 −0.00411 | 89.69 +0.20 −0.20 | 0.350 +0.203 −0.220 | 64.47 +4.34 −4.57 | 3.307 +0.248 −0.281 | 3810 +568 −490 | ok, 2 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.32; 7.1 and above the same search at other phases are needed).

**Timing:** 2 times: too few for a line.

**Velocities:** no velocities.

![EPIC 201238110 b folded, K2](figures/EPIC_201238110_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** EPIC 201238110 b subtracted; 15,946 points over 24.9692 d, white noise 16880 ppm; periods 0.5 to 12.485 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.39286 d | 12500 | 0.26 | 5.542 | 9 | candidate |
| 0.8747266 d | 6907 | 0.282 | 5.305 | 25 | alias |
| 2.623597 d | 13440 | 0.231 | 5.278 | 8 | alias |
| 7.178454 d | 14290 | 0.407 | 5.259 | 4 | alias (single event: one transit carries 50% of the SNR²) |
| 0.562194 d | 5373 | 0.275 | 5.085 | 39 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** EPIC 201238110 b subtracted; 3,269 points over 79.9295 d, white noise 1031 ppm; periods 0.5 to 39.965 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 35.73574 d | 6368 | 2.16 | 8.252 | 2 | candidate (single event: one transit carries 54% of the SNR²) |
| 17.86558 d | 3696 | 1.88 | 6.539 | 4 | alias (single event: one transit carries 54% of the SNR²; one transit deviates (epoch 1, -3.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.1σ; odd/even depths differ by 5.1σ (794 and 6356 ppm): an eclipsing binary at 35.7312 d?) |
| 37.33305 d | 3631 | 4.68 | 6.502 | 2 | candidate (single event: one transit carries 83% of the SNR²) |
| 23.87526 d | 2859 | 4.82 | 6.32 | 4 | alias (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 2, 3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.1σ (1108 and 4604 ppm): an eclipsing binary at 47.7505 d?) |
| 19.12315 d | 2598 | 4.43 | 6.151 | 4 | candidate (single event: one transit carries 73% of the SNR²) |

![Periodogram, K2](figures/residual_k2.svg)

