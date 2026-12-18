# EPIC 206024342

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 75266189 | 2 | 2 min | 25,362 | 2459448 to 2460828 |
| K2 | ktwo206024342 | 1 | 29 min | 2,902 | 2456977 to 2457046 |

## EPIC 206024342 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 3.45) | — | — | — | — | — | — | — | not run |
| K2 | 12 | not recovered (fold SNR 2.53) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.45; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.53; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## EPIC 206024342 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 42 | not recovered (fold SNR 2.04) | — | — | — | — | — | — | — | not run |
| K2 | 66 | not recovered (fold SNR 2.18) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.04; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.18; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## EPIC 206024342 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 4.02) | — | — | — | — | — | — | — | not run |
| K2 | 4 | not recovered (fold SNR 4.01) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.02; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.01; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** EPIC 206024342 b, EPIC 206024342 c, EPIC 206024342 d subtracted; 25,245 points over 1380.34 d, white noise 5048 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.546347 d | 1856 | 1.08 | 5.834 | 10 | candidate |
| 16.65881 d | 3145 | 1.24 | 5.829 | 3 | candidate |
| 2.727191 d | 1956 | 0.775 | 5.706 | 12 | candidate |
| 2.421332 d | 2146 | 0.514 | 5.704 | 15 | candidate |
| 6.727115 d | 2055 | 3.72 | 5.416 | 3 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** EPIC 206024342 b, EPIC 206024342 c, EPIC 206024342 d subtracted; 2,771 points over 69.0795 d, white noise 245.2 ppm; periods 0.5 to 34.54 d; the periodogram's noise floor is SNR 16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 32.99758 d | 15420 | 4.06 | 74.61 | 1 | threshold (1 transit with data) |
| 34.45736 d | 15210 | 4.24 | 74.6 | 1 | alias (1 transit with data) |
| 32.23108 d | 15370 | 3.84 | 72.34 | 1 | alias (1 transit with data; odd/even depths differ by 40.0σ (15510 and -82 ppm): an eclipsing binary at 64.4622 d?) |
| 28.21533 d | 15560 | 3.67 | 70.53 | 1 | alias (1 transit with data) |
| 24.19348 d | 15380 | 3.47 | 67.44 | 2 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 2, -13.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.7σ; odd/even depths differ by 18.5σ (15750 and 5124 ppm): an eclipsing binary at 48.3870 d?; odd/even transits offset by -38.1 min (4.4σ): an eccentric eclipsing binary at 48.3870 d?) |

![Periodogram, K2](figures/residual_k2.svg)

