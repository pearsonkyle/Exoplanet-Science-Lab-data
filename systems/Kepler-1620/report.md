# Kepler-1620

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273045068 | 8 | 30 min, 10 min, 2 min | 78,478 | 2458683 to 2460559 |
| Kepler | kplr010026502 | 14 | 29 min | 51,732 | 2454965 to 2456424 |

## Kepler-1620 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 4.74) | — | — | — | — | — | — | — | not run |
| Kepler | 11 | folded (SNR 8.12) | — | 0.01160 +0.00113 −0.00105 | 89.48 +0.29 −0.25 | 0.762 +0.111 −0.304 | 82.75 +28.49 −18.83 | 6.142 +0.562 −0.313 | 135 +27 −23 | ok, 11 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.74; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 14 transits folded at one period: T0 2455651.06220 ± 0.00787, P 101.9524612 ± 0.0019 d, 119 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1620 b folded, Kepler](figures/Kepler-1620_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1620 b subtracted; 78,054 points over 1875.84 d, white noise 6561 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.84. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.22739 d | 13220 | 1.89 | 7.724 | 2 | alias (single event: one transit carries 51% of the SNR²) |
| 88.92078 d | 6511 | 4.78 | 7.038 | 3 | candidate (single event: one transit carries 53% of the SNR²) |
| 71.22513 d | 8844 | 2.39 | 6.924 | 3 | candidate (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 0, 2.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.8σ (2640 and 11722 ppm): an eclipsing binary at 142.4503 d?) |
| 44.51701 d | 5299 | 2.6 | 6.867 | 4 | candidate (one transit deviates (epoch 0, 4.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ (3512 and 8283 ppm): an eclipsing binary at 89.0340 d?) |
| 49.20479 d | 5444 | 1.36 | 6.845 | 3 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1620 b subtracted; 51,537 points over 1459.45 d, white noise 149.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.19871 d | 119 | 2.53 | 5.611 | 13 | candidate (one transit deviates (epoch 0, 3.9σ; another planet's transit or a gap's edge?)) |
| 47.89313 d | 93.81 | 1.94 | 5.283 | 22 | candidate |
| 87.9881 d | 108.1 | 2.37 | 5.029 | 13 | candidate (single event: one transit carries 65% of the SNR²) |
| 41.1417 d | 66.9 | 2.89 | 4.946 | 27 | alias |
| 6.908364 d | 57.75 | 0.656 | 4.886 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

