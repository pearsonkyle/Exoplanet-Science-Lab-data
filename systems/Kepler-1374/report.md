# Kepler-1374

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008884274 | 14 | 29 min | 54,970 | 2455185 to 2456424 |

## Kepler-1374 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 107 | folded (SNR 17.3) | — | 0.02456 +0.00096 −0.00107 | 88.67 +0.28 −0.22 | 0.581 +0.071 −0.097 | 25.04 +1.39 −1.31 | 2.748 +0.103 −0.112 | 603 +48 −52 | ok, 104 windows |

Kepler: too shallow to time transit by transit; all 116 transits folded at one period: T0 2455800.00589 ± 0.00235, P 10.6527132 ± 0.0000701 d, 578 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1374 b folded, Kepler](figures/Kepler-1374_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1374 b subtracted; 54,793 points over 1238.54 d, white noise 671.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.14533 d | 1255 | 1.01 | 8.495 | 4 | threshold |
| 62.15379 d | 857.8 | 1.29 | 6.944 | 9 | candidate (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 11, 10.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.7σ; odd/even depths differ by 4.0σ (1457 and 449 ppm): an eclipsing binary at 124.3076 d?) |
| 74.57725 d | 297.1 | 9.47 | 6.834 | 17 | alias |
| 40.07394 d | 596.7 | 1.45 | 6.814 | 28 | alias (odd/even depths differ by 4.5σ (221 and 1010 ppm): an eclipsing binary at 80.1479 d?) |
| 8.971006 d | 131.8 | 3.97 | 5.483 | 132 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

