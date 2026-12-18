# TIC 260969020

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 260969020 | 23 | 30 min, 10 min, 3 min | 136,119 | 2458325 to 2460908 |

## TIC 260969020 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 62 | folded (SNR 19) | — | 0.02853 +0.00092 −0.00097 | 88.57 +0.23 −0.22 | 0.598 +0.060 −0.073 | 23.95 +1.16 −1.21 | 2.268 +0.069 −0.066 | 814 +53 −54 | ok, 60 windows |

TESS: too shallow to time transit by transit; all 81 transits folded at one period: T0 2459615.88369 ± 0.00192, P 8.4858936 ± 0.0000218 d, 767 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (39 velocities: Gaia RVS, 39): the sets are too coarse for this planet: K < 600.6 m/s, mass < 5.06 M Jup (95%), e held.

![TIC 260969020 b folded, TESS](figures/TIC_260969020_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 260969020 b subtracted; 135,211 points over 2582.17 d, white noise 974.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 219. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.99671 d | 625600 | 0.854 | 933.5 | 1 |  (1 transit with data) |
| 82.56138 d | 184500 | 0.969 | 655.3 | 3 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 30, 1099.8σ; another planet's transit or a gap's edge?)) |
| 78.79102 d | 196200 | 0.507 | 610.1 | 4 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 32, 984.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 1121.3σ; odd/even depths differ by 1131.5σ (610 and 878569 ppm): an eclipsing binary at 157.5820 d?) |
| 86.0785 d | 138700 | 0.517 | 513.9 | 4 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 29, 979.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 395.9σ; odd/even depths differ by 275.7σ (183996 and 991 ppm): an eclipsing binary at 172.1570 d?) |
| 25.93724 d | 53330 | 1.02 | 476.6 | 16 | threshold (single event: one transit carries 70% of the SNR²; inconsistent depths: χ²/dof 170110.6; odd/even depths differ by 24.2σ; odd/even depths differ by 29.5σ (50294 and 56952 ppm): an eclipsing binary at 51.8745 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

