# Kepler-1284

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159726546 | 3 | 2 min | 46,636 | 2460480 to 2460559 |
| Kepler | kplr010468885 | 17 | 29 min | 64,814 | 2454965 to 2456424 |

## Kepler-1284 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 99 | not recovered (fold SNR 3.18) | — | — | — | — | — | — | — | not run |
| Kepler | 1998 | folded (SNR 19) | — | 0.01380 +0.00062 −0.00061 | 80.63 +1.75 −1.48 | 0.609 +0.078 −0.096 | 3.74 +0.18 −0.16 | 1.124 +0.064 −0.065 | 190 +18 −17 | ok, 1981 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.18; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 2146 transits folded at one period: T0 2455694.22992 ± 0.000957, P 0.6640748 ± 0.00000151 d, 167 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1284 b folded, Kepler](figures/Kepler-1284_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1284 b subtracted; 46,375 points over 79.3183 d, white noise 44360 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.88281 d | 33680 | 1.36 | 7.162 | 4 | candidate (single event: one transit carries 74% of the SNR²) |
| 22.07962 d | 14350 | 5.69 | 6.314 | 4 | candidate (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 0, 3.6σ; another planet's transit or a gap's edge?)) |
| 2.839255 d | 11790 | 1.27 | 6.269 | 22 | candidate |
| 7.441888 d | 18780 | 1.39 | 6.046 | 8 | alias (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 0, 5.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.1σ (7664 and 33373 ppm): an eclipsing binary at 14.8838 d?) |
| 11.53005 d | 22550 | 1.11 | 5.935 | 6 | candidate (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 0, 4.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1284 b subtracted; 64,651 points over 1459.45 d, white noise 527.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.060889 d | 117.2 | 1.74 | 7.802 | 427 | threshold |
| 6.121731 d | 121.7 | 2.3 | 6.559 | 216 | alias |
| 2.251313 d | 151.2 | 0.42 | 5.756 | 0 |  (0 transits with data) |
| 97.66433 d | 423.2 | 2.54 | 5.676 | 12 | candidate (single event: one transit carries 52% of the SNR²) |
| 2.160484 d | 112 | 0.631 | 5.375 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

