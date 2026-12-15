# Kepler-1484

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137816475 | 4 | 2 min | 71,750 | 2460313 to 2460559 |
| Kepler | kplr002995392 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1484 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.3) | — | — | — | — | — | — | — | not run |
| Kepler | 45 | folded (SNR 12.3) | — | 0.01813 +0.00079 −0.00077 | 89.70 +0.22 −0.30 | 0.213 +0.186 −0.153 | 39.84 +2.59 −2.54 | 5.715 +0.328 −0.305 | 329 +29 −27 | ok, 44 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.3; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 48 transits folded at one period: T0 2455704.67575 ± 0.0048, P 30.4547974 ± 0.000347 d, 322 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1484 b folded, Kepler](figures/Kepler-1484_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1484 b subtracted; 71,374 points over 246.345 d, white noise 34660 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 40.95717 d | 26670 | 3.83 | 9.27 | 2 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 5, -2.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.8σ (15883 and 37562 ppm): an eclipsing binary at 81.9143 d?) |
| 51.19232 d | 25950 | 4.16 | 9.265 | 2 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 0, 2.6σ; another planet's transit or a gap's edge?)) |
| 0.8822516 d | 2817 | 5.85 | 8.579 | 119 | candidate |
| 25.39192 d | 15570 | 3.86 | 7.602 | 4 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 0, 5.4σ; another planet's transit or a gap's edge?)) |
| 1.764054 d | 3998 | 4.06 | 7.487 | 59 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1484 b subtracted; 64,599 points over 1459.45 d, white noise 524.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.506638 d | 191 | 0.733 | 5.693 | 0 |  (0 transits with data) |
| 7.816374 d | 194.7 | 0.846 | 5.646 | 0 |  (0 transits with data) |
| 2.740539 d | 136.5 | 0.595 | 5.594 | 0 |  (0 transits with data) |
| 1.4885 d | 115.1 | 0.449 | 5.593 | 0 |  (0 transits with data) |
| 7.282814 d | 147.2 | 1.3 | 5.433 | 113 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

