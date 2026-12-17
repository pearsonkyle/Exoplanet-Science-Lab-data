# Kepler-743

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271760755 | 10 | 30 min, 2 min | 151,579 | 2458683 to 2460559 |
| Kepler | kplr007295235 | 23 | 29 min, 59 s | 457,321 | 2454954 to 2456424 |

## Kepler-743 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 81 | not recovered (fold SNR 3.99) | — | — | — | — | — | — | — | not run |
| Kepler | 401 | folded (SNR 52.5) | — | 0.01645 +0.00070 −0.00066 | 84.30 +0.22 −0.20 | 0.928 +0.006 −0.006 | 9.35 +0.32 −0.27 | 1.078 +0.027 −0.023 | 271 +24 −21 | ok, 92 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.99; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 436 transits folded at one period: T0 2455689.36478 ± 0.00089, P 3.1792627 ± 0.00000666 d, 173 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-743 b folded, Kepler](figures/Kepler-743_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-743 b subtracted; 151,050 points over 1875.84 d, white noise 3172 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.69. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 75.46349 d | 2792 | 3.57 | 8.636 | 2 | candidate (single event: one transit carries 75% of the SNR²) |
| 66.89123 d | 1726 | 3.88 | 7.491 | 3 | candidate (single event: one transit carries 81% of the SNR²; odd/even depths differ by 3.5σ; odd/even depths differ by 3.6σ (2781 and 1089 ppm): an eclipsing binary at 133.7825 d?) |
| 95.27701 d | 2749 | 4.23 | 7.26 | 3 | candidate (single event: one transit carries 69% of the SNR²) |
| 69.42326 d | 1674 | 3.28 | 7.215 | 3 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 26, 3.1σ; another planet's transit or a gap's edge?)) |
| 68.17088 d | 1596 | 3.28 | 7.103 | 3 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 26, 3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (570 and 2111 ppm): an eclipsing binary at 136.3418 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-743 b subtracted; 456,156 points over 1470.42 d, white noise 79.54 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 62.28127 d | 68.02 | 2.91 | 7.405 | 20 | candidate (inconsistent depths: χ²/dof 3.0) |
| 1.531784 d | 8.102 | 3.61 | 6.446 | 836 | alias (inconsistent depths: χ²/dof 1.7) |
| 1.116187 d | 9.286 | 2.08 | 6.445 | 1153 | alias (inconsistent depths: χ²/dof 1.4) |
| 4.430632 d | 13.44 | 3.75 | 6.427 | 291 | alias (inconsistent depths: χ²/dof 1.5) |
| 3.534047 d | 10.35 | 4.35 | 6.059 | 369 | alias (inconsistent depths: χ²/dof 1.6) |

![Periodogram, Kepler](figures/residual_kepler.svg)

