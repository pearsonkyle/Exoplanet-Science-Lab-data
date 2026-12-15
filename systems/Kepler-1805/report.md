# Kepler-1805

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120422519 | 6 | 10 min, 2 min | 75,765 | 2459391 to 2460533 |
| Kepler | kplr005601258 | 13 | 29 min | 50,173 | 2454965 to 2456391 |

## Kepler-1805 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 2.71) | — | — | — | — | — | — | — | not run |
| Kepler | 121 | folded (SNR 20.1) | — | 0.02035 +0.00173 −0.00184 | 88.25 +0.29 −0.24 | 0.732 +0.073 −0.101 | 23.79 +1.21 −1.17 | 2.023 +0.234 −0.211 | 414 +74 −72 | ok, 14 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.71; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 130 transits folded at one period: T0 2455680.98218 ± 0.00155, P 8.8477989 ± 0.0000334 d, 373 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1805 b folded, Kepler](figures/Kepler-1805_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1805 b subtracted; 75,365 points over 1142.49 d, white noise 13650 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 5.49. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.7439 d | 13470 | 2.72 | 7.807 | 2 | alias (single event: one transit carries 61% of the SNR²) |
| 57.8896 d | 13460 | 2.72 | 7.806 | 2 | alias (single event: one transit carries 61% of the SNR²) |
| 84.60788 d | 13460 | 2.72 | 7.806 | 2 | candidate (single event: one transit carries 61% of the SNR²) |
| 29.67854 d | 10300 | 0.992 | 7.004 | 4 | candidate |
| 5.589208 d | 2873 | 1.81 | 6.477 | 28 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1805 b subtracted; 49,999 points over 1426.41 d, white noise 325.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.26302 d | 688.7 | 0.884 | 8.31 | 0 |  (0 transits with data) |
| 40.92467 d | 263 | 2.44 | 7.542 | 25 | candidate (one transit deviates (epoch 32, 4.3σ; another planet's transit or a gap's edge?)) |
| 79.18796 d | 534.8 | 1.01 | 7.376 | 2 | candidate (odd/even depths differ by 3.2σ (823 and 356 ppm): an eclipsing binary at 158.3759 d?) |
| 10.90312 d | 105.8 | 2.66 | 6.296 | 98 | candidate (inconsistent depths: χ²/dof 2.1) |
| 64.98598 d | 388.4 | 1.31 | 6.145 | 10 | candidate (single event: one transit carries 72% of the SNR²; inconsistent depths: χ²/dof 15.5; odd/even depths differ by 6.7σ; odd/even depths differ by 5.3σ (43 and 716 ppm): an eclipsing binary at 129.9720 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

