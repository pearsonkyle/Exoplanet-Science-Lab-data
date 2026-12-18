# EPIC 248847494

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| K2 | ktwo248847494 | 1 | 29 min | 3,463 | 2457906 to 2457985 |

## EPIC 248847494 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 1 | folded (SNR 13) | — | — | — | — | — | — | — | not constrained (the likelihood is flat), 1 window |

K2: too shallow to time transit by transit; all 1 transits folded at one period: T0 2457966.29760 ± 0.0138, P 3640.1593750 ± 2.81 d, 667 ppm in the fold.

K2 fit: The sampler stopped before it converged (likelihood is flat over the whole prior): the uncertainties are approximate.

K2 fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (27 velocities: Gaia RVS, 27): the sets are too coarse for this planet: K < 1281 m/s, mass < 101.8 M Jup (95%), e held.

![EPIC 248847494 b folded, K2](figures/EPIC_248847494_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**K2:** EPIC 248847494 b subtracted; 3,332 points over 79.1938 d, white noise 124.9 ppm; periods 0.5 to 39.597 d; the periodogram's noise floor is SNR 4.75. Listed: 33.52966 d (1093 ppm, SNR 17.53, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.52966 d | 1093 | 5.28 | 17.53 | 2 | candidate (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 1, -7.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.8σ; odd/even depths differ by 11.2σ (169 and 1363 ppm): an eclipsing binary at 67.0593 d?) |
| 39.58764 d | 1098 | 5.1 | 17.29 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, -8.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.0σ; odd/even depths differ by 11.3σ (91 and 1491 ppm): an eclipsing binary at 79.1753 d?) |
| 30.38711 d | 526.5 | 13.3 | 16.92 | 3 | alias (single event: one transit carries 81% of the SNR²; inconsistent depths: χ²/dof 75.1; odd/even depths differ by 10.3σ; odd/even depths differ by 10.3σ (95 and 765 ppm): an eclipsing binary at 60.7742 d?) |
| 20.31609 d | 436.4 | 11.6 | 14.89 | 4 | alias (single event: one transit carries 81% of the SNR²; inconsistent depths: χ²/dof 75.1; odd/even depths differ by 4.2σ; odd/even depths differ by 3.9σ (330 and 558 ppm): an eclipsing binary at 40.6322 d?) |
| 27.61577 d | 832.4 | 5.37 | 14.79 | 3 | alias (single event: one transit carries 100% of the SNR²; inconsistent depths: χ²/dof 87.9; odd/even depths differ by 11.4σ; odd/even depths differ by 11.9σ (58 and 1277 ppm): an eclipsing binary at 55.2315 d?) |

![Periodogram, K2](figures/residual_k2.svg)

