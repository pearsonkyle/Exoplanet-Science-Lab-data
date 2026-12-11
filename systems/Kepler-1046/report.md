# Kepler-1046

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272601000 | 8 | 30 min, 2 min | 107,169 | 2458683 to 2460559 |
| Kepler | kplr010024701 | 15 | 29 min | 52,201 | 2454954 to 2456424 |

## Kepler-1046 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 2.81) | — | — | — | — | — | — | — | not run |
| Kepler | 78 | folded (SNR 23.9) | — | 0.01536 +0.00042 −0.00039 | 88.16 +0.21 −0.19 | 0.776 +0.032 −0.040 | 24.24 +1.64 −1.39 | 2.962 +0.058 −0.048 | 236 +13 −12 | ok, 74 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.81; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 85 transits folded at one period: T0 2455690.81201 ± 0.00251, P 14.3750385 ± 0.0000849 d, 198 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1046 b folded, Kepler](figures/Kepler-1046_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1046 b subtracted; 106,674 points over 1875.84 d, white noise 5807 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.59. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.8683 d | 4319 | 2.32 | 6.513 | 2 | candidate (single event: one transit carries 56% of the SNR²) |
| 83.09269 d | 4319 | 2.32 | 6.512 | 2 | alias (single event: one transit carries 56% of the SNR²) |
| 71.76187 d | 4322 | 2.32 | 6.505 | 2 | alias (single event: one transit carries 56% of the SNR²) |
| 61.23721 d | 3969 | 2.52 | 6.314 | 2 | alias (single event: one transit carries 60% of the SNR²) |
| 6.737738 d | 2405 | 0.398 | 6.257 | 23 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1046 b subtracted; 51,986 points over 1470.42 d, white noise 122.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.15346 d | 151.9 | 3.48 | 8.136 | 14 | candidate (inconsistent depths: χ²/dof 5.8) |
| 33.77127 d | 102.5 | 2.95 | 7.709 | 31 | candidate (single event: one transit carries 57% of the SNR²; inconsistent depths: χ²/dof 8.8) |
| 56.428 d | 81.89 | 7.78 | 7.295 | 18 | alias (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 6.9) |
| 34.257 d | 82.85 | 2.97 | 6.294 | 31 | candidate (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 30, 9.0σ; another planet's transit or a gap's edge?)) |
| 45.08991 d | 70.15 | 5.48 | 6.271 | 25 | candidate (single event: one transit carries 69% of the SNR²; inconsistent depths: χ²/dof 9.9) |

![Periodogram, Kepler](figures/residual_kepler.svg)

