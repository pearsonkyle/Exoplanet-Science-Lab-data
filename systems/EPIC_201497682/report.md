# EPIC 201497682

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 301610040 | 3 | 2 min | 47,240 | 2459527 to 2460285 |
| K2 | ktwo201497682 | 1 | 29 min | 3,354 | 2456810 to 2456890 |

## EPIC 201497682 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 31 | not recovered (fold SNR 2.7) | — | — | — | — | — | — | — | not run |
| K2 | 32 | not recovered (fold SNR 3.55) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.7; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.55; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** EPIC 201497682 b subtracted; 47,083 points over 758.922 d, white noise 6923 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 4.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.11952 d | 4572 | 0.496 | 6.451 | 8 | candidate |
| 14.93459 d | 2289 | 3.31 | 6.075 | 4 | candidate |
| 0.8234 d | 1819 | 0.258 | 5.907 | 82 | candidate |
| 1.878078 d | 2210 | 0.366 | 5.675 | 36 | candidate |
| 0.9619563 d | 1503 | 0.392 | 5.508 | 68 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** EPIC 201497682 b subtracted; 3,257 points over 79.9292 d, white noise 334.9 ppm; periods 0.5 to 39.965 d; the periodogram's noise floor is SNR 4.87. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.56122 d | 4100 | 1.83 | 15.87 | 1 |  (1 transit with data) |
| 21.91932 d | 1857 | 1.96 | 14.93 | 3 | alias (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 3, -9.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.8σ; odd/even depths differ by 14.5σ (-127 and 3433 ppm): an eclipsing binary at 43.8386 d?) |
| 33.5374 d | 2965 | 1.39 | 14.78 | 2 | candidate (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 0, -5.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.5σ; odd/even depths differ by 7.1σ (4253 and 1312 ppm): an eclipsing binary at 67.0748 d?) |
| 21.40278 d | 1351 | 3.34 | 14.43 | 4 | alias (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 67.3; odd/even depths differ by 14.1σ; odd/even depths differ by 13.5σ (160 and 2701 ppm): an eclipsing binary at 42.8056 d?) |
| 19.77131 d | 1997 | 2.76 | 13.96 | 2 | threshold (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 1, -6.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.3σ; odd/even depths differ by 9.3σ (607 and 3157 ppm): an eclipsing binary at 39.5426 d?) |

![Periodogram, K2](figures/residual_k2.svg)

