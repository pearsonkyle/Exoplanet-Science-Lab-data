# Kepler-826

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120355363 | 9 | 30 min, 10 min, 2 min | 68,090 | 2458683 to 2460533 |
| Kepler | kplr004136466 | 17 | 29 min, 59 s | 115,439 | 2454954 to 2456424 |

## Kepler-826 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 52 | not recovered (fold SNR 3.14) | — | — | — | — | — | — | — | not run |
| Kepler | 276 | folded (SNR 22.3) | — | 0.01042 +0.00032 −0.00031 | 85.24 +0.48 −0.41 | 0.707 +0.035 −0.046 | 8.54 +0.37 −0.35 | 2.908 +0.120 −0.097 | 109 +7 −6 | ok, 281 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.14; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 309 transits folded at one period: T0 2455688.86359 ± 0.00246, P 4.4875947 ± 0.000026 d, 95.7 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-826 b folded, Kepler](figures/Kepler-826_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-826 b subtracted; 67,689 points over 1849.77 d, white noise 4596 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.69282 d | 6205 | 5.52 | 9.236 | 2 | candidate (single event: one transit carries 76% of the SNR²) |
| 67.63555 d | 6632 | 3.92 | 8.587 | 3 | alias (single event: one transit carries 84% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 3.2σ (4096 and 9009 ppm): an eclipsing binary at 135.2711 d?) |
| 0.5140957 d | 382.8 | 2.94 | 7.828 | 435 | alias (inconsistent depths: χ²/dof 1.3) |
| 0.5025461 d | 334.8 | 3.05 | 7.075 | 447 | alias (inconsistent depths: χ²/dof 1.7) |
| 19.07594 d | 1281 | 5.97 | 6.31 | 13 | candidate (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 6.2) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-826 b subtracted; 115,138 points over 1470.42 d, white noise 153.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.02914 d | 55.86 | 2.46 | 5.473 | 58 | alias |
| 0.7294462 d | 22.9 | 0.469 | 5.373 | 50 | candidate |
| 0.5753436 d | 26.87 | 0.246 | 5.141 | 63 | alias |
| 2.388304 d | 32.28 | 0.688 | 5.064 | 15 | alias |
| 3.492613 d | 21.43 | 2.19 | 4.977 | 367 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

