# EPIC 212424622

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 297146115 | 1 | 2 min | 11,660 | 2460775 to 2460799 |
| K2 | ktwo212424622 | 2 | 29 min, 59 s | 99,180 | 2457218 to 2458247 |

## EPIC 212424622 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.62) | — | — | — | — | — | — | — | not run |
| K2 | 8 | not recovered (fold SNR 4.49) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.62; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.49; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** EPIC 212424622 b subtracted; 11,584 points over 23.7109 d, white noise 5105 ppm; periods 0.5 to 10.948 d; the periodogram's noise floor is SNR 3.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.729038 d | 1810 | 4.83 | 6.44 | 3 | alias (single event: one transit carries 53% of the SNR²) |
| 4.372981 d | 1456 | 4.12 | 6.13 | 5 | alias |
| 4.886612 d | 1906 | 2.16 | 5.302 | 4 | candidate |
| 0.7991451 d | 873.9 | 2.02 | 5.145 | 19 | candidate |
| 7.598505 d | 1740 | 3.32 | 5.129 | 3 | candidate (single event: one transit carries 61% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** EPIC 212424622 b subtracted; 98,401 points over 1028.59 d, white noise 152.2 ppm; periods 0.5 to 90.487 d; the periodogram's noise floor is SNR 7.45. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 41.23485 d | 1070 | 7.02 | 21.39 | 3 | candidate (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 0, 3.3σ; another planet's transit or a gap's edge?)) |
| 83.13515 d | 1369 | 5.02 | 18.17 | 2 | alias (single event: one transit carries 57% of the SNR²) |
| 38.79982 d | 984.4 | 4.02 | 16.69 | 4 | alias (inconsistent depths: χ²/dof 39.3; odd/even depths differ by 3.1σ; odd/even depths differ by 3.7σ (1238 and 806 ppm): an eclipsing binary at 77.5996 d?; odd/even transits offset by 63.4 min (5.4σ): an eccentric eclipsing binary at 77.5996 d?) |
| 12.95612 d | 435.7 | 5.48 | 14.55 | 12 | alias (inconsistent depths: χ²/dof 29.6; odd/even depths differ by 7.1σ; odd/even depths differ by 7.1σ (662 and 238 ppm): an eclipsing binary at 25.9122 d?) |
| 36.25165 d | 992.5 | 4.2 | 13.93 | 3 | alias (single event: one transit carries 60% of the SNR²; odd/even transits offset by 49.2 min (3.7σ): an eccentric eclipsing binary at 72.5033 d?) |

![Periodogram, K2](figures/residual_k2.svg)

