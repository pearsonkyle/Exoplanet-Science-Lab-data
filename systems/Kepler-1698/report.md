# Kepler-1698

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138105005 | 7 | 30 min, 2 min | 112,497 | 2458683 to 2460559 |
| Kepler | kplr004164922 | 15 | 29 min | 52,282 | 2454954 to 2456424 |

## Kepler-1698 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 150 | not recovered (fold SNR 2.09) | — | — | — | — | — | — | — | not run |
| Kepler | 884 | folded (SNR 33.2) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.09; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 956 transits folded at one period: T0 2455689.38844 ± 0.000996, P 1.2106964 ± 0.00000284 d, 135 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1698 b subtracted; 112,138 points over 1875.84 d, white noise 4149 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 55700000. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.15714 d | 949900 | 6.8 | 1071 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 19, -278.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 289.1σ; odd/even depths differ by 865.9σ (5459 and 1017496 ppm): an eclipsing binary at 192.3143 d?) |
| 75.46987 d | 142000 | 7.52 | 442.6 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 993.9σ; another planet's transit or a gap's edge?)) |
| 84.39267 d | 118500 | 7.52 | 404.9 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 1021.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 1087.5σ; odd/even depths differ by 1087.5σ (2158 and 989242 ppm): an eclipsing binary at 168.7853 d?) |
| 99.75022 d | 117500 | 7.52 | 400.6 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 1022.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 1089.1σ; odd/even depths differ by 1105.5σ (1574 and 989241 ppm): an eclipsing binary at 199.5004 d?) |
| 58.93557 d | 131500 | 6.79 | 398.7 | 3 | threshold (single event: one transit carries 100% of the SNR²; inconsistent depths: χ²/dof 534515.3; odd/even depths differ by 78.1σ; odd/even depths differ by 164.7σ (5450 and 136942 ppm): an eclipsing binary at 117.8711 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1698 b subtracted; 52,041 points over 1470.42 d, white noise 111 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.074288 d | 59.14 | 6.24 | 14.82 | 1009 | threshold (inconsistent depths: χ²/dof 1.9) |
| 1.384165 d | 53.57 | 9.45 | 13.55 | 784 | threshold (inconsistent depths: χ²/dof 2.1) |
| 0.6459111 d | 36.42 | 6.51 | 11.88 | 1678 | threshold (inconsistent depths: χ²/dof 2.3) |
| 2.148622 d | 63.57 | 6.07 | 11.2 | 506 | alias (inconsistent depths: χ²/dof 2.0; secondary eclipse at phase 0.490, 88% of the transit's depth (SNR 9.9): a companion that bright is a star (eclipsing binary)) |
| 0.5696108 d | 33.27 | 5.52 | 11.17 | 1904 | threshold (inconsistent depths: χ²/dof 2.3) |

![Periodogram, Kepler](figures/residual_kepler.svg)

