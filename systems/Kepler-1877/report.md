# Kepler-1877

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271355270 | 10 | 30 min, 2 min | 147,007 | 2458683 to 2460559 |
| Kepler | kplr009898447 | 18 | 29 min | 65,262 | 2454954 to 2456424 |

## Kepler-1877 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 106 | not recovered (fold SNR 2.31) | — | — | — | — | — | — | — | not run |
| Kepler | 566 | folded (SNR 15.8) | — | 0.00502 +0.00019 −0.00020 | 88.93 +0.72 −1.03 | 0.138 +0.130 −0.093 | 7.34 +0.26 −0.24 | 2.452 +0.090 −0.095 | 25 +2 −2 | ok, 323 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.31; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 611 transits folded at one period: T0 2455689.16704 ± 0.00203, P 2.3775288 ± 0.0000114 d, 26.1 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1877 b folded, Kepler](figures/Kepler-1877_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1877 b subtracted; 146,402 points over 1875.82 d, white noise 2768 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.62. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.632581 d | 229.7 | 3.58 | 6.764 | 95 | candidate |
| 61.50393 d | 1242 | 2.73 | 6.527 | 4 | candidate |
| 1.756329 d | 238.5 | 1.76 | 6.105 | 143 | candidate |
| 0.877507 d | 247.1 | 0.818 | 6.064 | 230 | alias |
| 40.01243 d | 1365 | 1.39 | 5.731 | 5 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1877 b subtracted; 65,057 points over 1470.42 d, white noise 71.33 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.003369 d | 13.83 | 2.68 | 6.59 | 338 | candidate |
| 25.782 d | 24.82 | 4.98 | 6.525 | 50 | candidate (one transit deviates (epoch 45, 4.3σ; another planet's transit or a gap's edge?)) |
| 51.56396 d | 34.99 | 4.94 | 6.478 | 26 | candidate (one transit deviates (epoch 22, 4.8σ; another planet's transit or a gap's edge?)) |
| 8.800475 d | 14.16 | 4.64 | 6.264 | 155 | candidate |
| 28.74712 d | 28.06 | 3.74 | 6.222 | 50 | alias (one transit deviates (epoch 23, 4.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

