# Kepler-1192

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123416753 | 3 | 2 min | 45,948 | 2460313 to 2460533 |
| Kepler | kplr008007644 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1192 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.38) | — | — | — | — | — | — | — | not run |
| Kepler | 56 | folded (SNR 16.3) | — | 0.02282 +0.00086 −0.00087 | 89.55 +0.29 −0.32 | 0.331 +0.186 −0.206 | 42.00 +2.57 −3.36 | 4.385 +0.166 −0.105 | 521 +40 −39 | ok, 55 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.38; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 58 transits folded at one period: T0 2455701.46418 ± 0.00385, P 25.2034034 ± 0.00023 d, 506 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1192 b folded, Kepler](figures/Kepler-1192_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1192 b subtracted; 45,655 points over 220.277 d, white noise 32130 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 4.54. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.46415 d | 21040 | 3.53 | 8.116 | 2 | alias (single event: one transit carries 59% of the SNR²) |
| 14.98263 d | 11920 | 3.93 | 7.067 | 4 | alias (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 11, 2.5σ; another planet's transit or a gap's edge?)) |
| 23.21613 d | 18190 | 3.28 | 6.67 | 2 | unstable (single event: one transit carries 78% of the SNR²) |
| 14.57804 d | 10800 | 4.2 | 6.615 | 4 | candidate (single event: one transit carries 66% of the SNR²) |
| 23.69029 d | 15300 | 3.58 | 6.568 | 3 | unstable (single event: one transit carries 79% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1192 b subtracted; 64,588 points over 1459.45 d, white noise 612.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 61.4664 d | 534.1 | 1.7 | 6.451 | 21 | candidate |
| 7.498641 d | 235.8 | 0.777 | 5.731 | 0 |  (0 transits with data) |
| 20.48858 d | 270.3 | 1.57 | 5.553 | 64 | alias |
| 5.835585 d | 170.8 | 1.03 | 5.407 | 23 | candidate |
| 10.95429 d | 224 | 1.08 | 5.378 | 23 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

