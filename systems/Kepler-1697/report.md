# Kepler-1697

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158551360 | 11 | 30 min, 2 min, 3 min | 168,635 | 2458683 to 2460559 |
| Kepler | kplr007742408 | 18 | 29 min | 65,261 | 2454954 to 2456424 |

## Kepler-1697 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.93) | — | — | — | — | — | — | — | not run |
| Kepler | 41 | folded (SNR 15.2) | — | 0.01152 +0.00062 −0.00058 | 89.31 +0.20 −0.17 | 0.630 +0.092 −0.142 | 52.44 +5.57 −4.89 | 3.844 +0.222 −0.156 | 133 +15 −13 | ok, 37 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.93; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 44 transits folded at one period: T0 2455700.20128 ± 0.00339, P 33.4966280 ± 0.000268 d, 127 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1697 b folded, Kepler](figures/Kepler-1697_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1697 b subtracted; 167,911 points over 1875.84 d, white noise 5434 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.09877 d | 7619 | 2.39 | 12.72 | 2 | candidate (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 22, 9.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.6σ; odd/even depths differ by 11.6σ (2860 and 17759 ppm): an eclipsing binary at 166.1975 d?) |
| 85.21322 d | 5318 | 4.3 | 12.29 | 2 | candidate (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 21, 10.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 12.1σ; odd/even depths differ by 12.2σ (13393 and 1883 ppm): an eclipsing binary at 170.4264 d?) |
| 13.11975 d | 1714 | 2.21 | 9.65 | 20 | threshold (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 27.6) |
| 26.71958 d | 2761 | 2.73 | 9.133 | 7 | threshold (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 70, 14.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.1σ (1540 and 3961 ppm): an eclipsing binary at 53.4392 d?) |
| 25.84526 d | 2784 | 1.65 | 8.711 | 9 | threshold (single event: one transit carries 81% of the SNR²; inconsistent depths: χ²/dof 29.3; odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (1600 and 3912 ppm): an eclipsing binary at 51.6905 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1697 b subtracted; 65,007 points over 1470.42 d, white noise 127 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.96. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 75.33307 d | 110 | 3.42 | 9.003 | 20 | candidate (inconsistent depths: χ²/dof 6.5) |
| 55.55586 d | 114.2 | 2.52 | 8.88 | 24 | candidate (inconsistent depths: χ²/dof 4.8) |
| 49.80989 d | 110 | 2.24 | 8.255 | 25 | alias (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 6.6) |
| 12.37061 d | 40.73 | 3.34 | 7.875 | 113 | candidate (inconsistent depths: χ²/dof 2.6) |
| 15.18052 d | 42.53 | 3.84 | 7.843 | 88 | candidate (inconsistent depths: χ²/dof 3.3) |

![Periodogram, Kepler](figures/residual_kepler.svg)

