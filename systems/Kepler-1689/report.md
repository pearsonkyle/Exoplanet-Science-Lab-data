# Kepler-1689

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137218786 | 9 | 30 min, 2 min | 147,802 | 2458683 to 2460559 |
| Kepler | kplr003545135 | 18 | 29 min | 65,265 | 2454954 to 2456424 |

## Kepler-1689 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | not recovered (fold SNR 2.81) | — | — | — | — | — | — | — | not run |
| Kepler | 160 | folded (SNR 19.7) | — | 0.00812 +0.00035 −0.00030 | 87.79 +0.26 −0.23 | 0.717 +0.044 −0.064 | 18.49 +0.90 −0.91 | 2.495 +0.168 −0.152 | 66 +6 −5 | ok, 146 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.81; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 172 transits folded at one period: T0 2455687.01950 ± 0.00205, P 8.4829236 ± 0.000041 d, 60.4 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1689 b folded, Kepler](figures/Kepler-1689_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1689 b subtracted; 147,235 points over 1875.84 d, white noise 3071 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.29391 d | 34680 | 2.62 | 23.49 | 1 |  (1 transit with data; odd/even depths differ by 19.4σ (1552 and 34510 ppm): an eclipsing binary at 190.5878 d?) |
| 76.59294 d | 4001 | 2.67 | 9.755 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 20.6σ; another planet's transit or a gap's edge?)) |
| 14.44206 d | 708.8 | 2.58 | 6.275 | 17 | candidate (single event: one transit carries 68% of the SNR²; inconsistent depths: χ²/dof 47.4) |
| 13.97215 d | 990.7 | 0.998 | 5.619 | 14 | candidate |
| 4.569107 d | 725.4 | 0.521 | 5.494 | 48 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1689 b subtracted; 65,044 points over 1470.42 d, white noise 74.72 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 90.58236 d | 63.29 | 3.18 | 7.366 | 15 | candidate (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 3, 10.3σ; another planet's transit or a gap's edge?)) |
| 91.64505 d | 74.24 | 2.2 | 7.113 | 14 | candidate (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 3, 9.5σ; another planet's transit or a gap's edge?)) |
| 3.204278 d | 22.28 | 0.663 | 6.254 | 0 |  (0 transits with data) |
| 2.248126 d | 13.54 | 1.09 | 5.813 | 122 | candidate |
| 4.788248 d | 16.5 | 1.51 | 5.782 | 272 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

