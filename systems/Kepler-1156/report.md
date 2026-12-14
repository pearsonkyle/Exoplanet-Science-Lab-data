# Kepler-1156

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158842046 | 5 | 2 min | 80,668 | 2460313 to 2460559 |
| Kepler | kplr009458343 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1156 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 3.11) | — | — | — | — | — | — | — | not run |
| Kepler | 115 | folded (SNR 18.2) | — | 0.01260 +0.00048 −0.00052 | 88.58 +0.47 −0.41 | 0.557 +0.104 −0.156 | 22.53 +1.83 −1.96 | 3.392 +0.210 −0.108 | 159 +12 −13 | ok, 110 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.11; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 122 transits folded at one period: T0 2455691.49827 ± 0.00289, P 11.8952044 ± 0.0000815 d, 147 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1156 b folded, Kepler](figures/Kepler-1156_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1156 b subtracted; 80,193 points over 246.344 d, white noise 12180 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 4.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 62.45336 d | 8568 | 2.8 | 7.022 | 2 | candidate (single event: one transit carries 71% of the SNR²) |
| 20.28565 d | 3454 | 3.59 | 6.463 | 7 | candidate (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 8, 4.4σ; another planet's transit or a gap's edge?)) |
| 33.11042 d | 4990 | 3.74 | 6.166 | 4 | candidate (single event: one transit carries 59% of the SNR²) |
| 15.11057 d | 3403 | 2.7 | 6.133 | 9 | candidate (single event: one transit carries 61% of the SNR²) |
| 26.85965 d | 4313 | 2.95 | 6.123 | 5 | candidate (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 8, -3.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1156 b subtracted; 64,586 points over 1459.45 d, white noise 199.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.780899 d | 58.03 | 1.42 | 5.441 | 134 | alias |
| 3.522464 d | 51 | 0.693 | 5.345 | 0 |  (0 transits with data) |
| 3.955504 d | 51.34 | 0.78 | 5.286 | 0 |  (0 transits with data) |
| 4.415538 d | 43.57 | 1.17 | 5.259 | 123 | candidate |
| 2.201146 d | 26.3 | 1.58 | 5.165 | 575 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

