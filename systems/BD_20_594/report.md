# BD+20 594

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26123781 | 5 | 2 min | 73,969 | 2459448 to 2460259 |
| K2 | ktwo210848071 | 1 | 29 min | 3,142 | 2457062 to 2457133 |

## BD+20 594 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 4.53) | — | — | — | — | — | — | — | not run |
| K2 | 2 | 2 | 5.02 | 0.02435 +0.00059 −0.00056 | 89.05 +0.07 −0.07 | 0.716 +0.027 −0.032 | 43.40 +1.59 −1.45 | 5.378 +0.118 −0.120 | 593 +29 −27 | ok, 2 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.53; 7.1 and above the same search at other phases are needed).

**Timing:** 2 times: too few for a line.

**Transits and velocities in one fit** (43 velocities: HARPS post-2015, 28; ESPRESSO18 SINGLEHR11 · DRS 3.3.10, 11; ESPRESSO19 SINGLEHR11 · DRS 3.3.10, 4; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 5.811 m/s, mass < 0.05828 M Jup (95%), e 0.409 +0.250 −0.207 (consistent with zero: under 0.808 at 95%). The catalogue: K 1.08 m/s, 0.01636103 M Jup, e 0.

![BD+20 594 b folded, K2](figures/BD_20_594_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** BD+20 594 b subtracted; 73,689 points over 811.672 d, white noise 1252 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 65.51353 d | 1487 | 1.36 | 9.027 | 2 | candidate (single event: one transit carries 79% of the SNR²) |
| 39.27115 d | 1054 | 1.38 | 7.979 | 3 | unstable (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 20, 3.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.5σ (638 and 1889 ppm): an eclipsing binary at 78.5423 d?) |
| 35.74089 d | 848.1 | 1.72 | 7.815 | 4 | candidate (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 22, 3.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.4σ (461 and 1177 ppm): an eclipsing binary at 71.4818 d?) |
| 33.75165 d | 1256 | 1.32 | 7.455 | 2 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 0, -3.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.2σ (1937 and 522 ppm): an eclipsing binary at 67.5033 d?) |
| 21.95367 d | 916.9 | 1.14 | 7.3 | 4 | candidate (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 36, 4.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** BD+20 594 b subtracted; 3,078 points over 70.7346 d, white noise 61.13 ppm; periods 0.5 to 35.367 d; the periodogram's noise floor is SNR 4.14. Listed: 11.61544 d (175.2 ppm, SNR 12.39, 6 transits); 33.1854 d (423.3 ppm, SNR 11.43, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.17555 d | 532.3 | 0.846 | 12.75 | 0 |  (0 transits with data) |
| 11.61544 d | 175.2 | 4.36 | 12.39 | 6 | candidate (inconsistent depths: χ²/dof 27.1) |
| 31.33072 d | 413.3 | 3.88 | 11.44 | 1 |  (1 transit with data) |
| 33.1854 d | 423.3 | 1.68 | 11.43 | 2 | candidate (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 0, 3.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ) |
| 29.87385 d | 422.7 | 3.24 | 11.37 | 1 |  (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)
