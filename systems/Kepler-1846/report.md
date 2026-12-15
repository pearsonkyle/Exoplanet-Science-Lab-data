# Kepler-1846

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271044777 | 10 | 30 min, 10 min, 2 min | 91,796 | 2458683 to 2460559 |
| Kepler | kplr008631504 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1846 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 3.44) | — | — | — | — | — | — | — | not run |
| Kepler | 92 | folded (SNR 16.4) | — | 0.01149 +0.00037 −0.00034 | 89.65 +0.24 −0.26 | 0.183 +0.128 −0.122 | 29.53 +0.77 −0.83 | 3.790 +0.083 −0.079 | 132 +9 −8 | ok, 90 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.44; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 99 transits folded at one period: T0 2455692.58321 ± 0.0033, P 14.8200010 ± 0.000116 d, 133 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1846 b folded, Kepler](figures/Kepler-1846_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1846 b subtracted; 91,386 points over 1875.84 d, white noise 9505 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.85. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 78.14195 d | 24380 | 3.49 | 12.44 | 2 | threshold (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 9, 5.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.9σ; odd/even depths differ by 7.6σ (41625 and 11673 ppm): an eclipsing binary at 156.2839 d?) |
| 87.48672 d | 22600 | 2.53 | 12.38 | 3 | candidate (single event: one transit carries 69% of the SNR²; inconsistent depths: χ²/dof 32.4) |
| 95.93667 d | 20810 | 3.54 | 12.22 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 7, 7.1σ; another planet's transit or a gap's edge?)) |
| 78.94939 d | 23990 | 2.75 | 10.53 | 3 | candidate (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 9, 2.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.0σ (33415 and 15149 ppm): an eclipsing binary at 157.8988 d?) |
| 70.33234 d | 14630 | 3.88 | 10.32 | 4 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 10, 9.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.8σ; odd/even depths differ by 7.7σ (1318 and 23734 ppm): an eclipsing binary at 140.6647 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1846 b subtracted; 64,563 points over 1459.45 d, white noise 187.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.738437 d | 60.09 | 1.03 | 5.449 | 19 | alias |
| 1.330568 d | 40.35 | 0.398 | 5.372 | 0 |  (0 transits with data) |
| 2.642661 d | 47.79 | 0.541 | 5.291 | 0 |  (0 transits with data) |
| 3.943546 d | 52.29 | 0.62 | 5.272 | 0 |  (0 transits with data) |
| 6.559029 d | 56.52 | 0.979 | 5.229 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

