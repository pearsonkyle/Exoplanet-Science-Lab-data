# Kepler-1993

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270700335 | 10 | 30 min, 10 min, 2 min | 88,934 | 2458683 to 2460559 |
| Kepler | kplr008890924 | 18 | 29 min | 65,262 | 2454954 to 2456424 |

## Kepler-1993 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.66) | — | — | — | — | — | — | — | not run |
| Kepler | 53 | folded (SNR 13.5) | — | 0.01550 +0.00116 −0.00097 | 86.14 +0.35 −0.38 | 0.942 +0.011 −0.013 | 13.99 +1.23 −1.14 | 5.520 +0.266 −0.243 | 240 +37 −29 | ok, 53 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.66; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 55 transits folded at one period: T0 2455684.32247 ± 0.00441, P 26.6566567 ± 0.000277 d, 136 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1993 b folded, Kepler](figures/Kepler-1993_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1993 b subtracted; 88,465 points over 1875.84 d, white noise 3367 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 90.81795 d | 3228 | 8.17 | 7.31 | 2 | candidate (single event: one transit carries 82% of the SNR²) |
| 80.35852 d | 2486 | 4.77 | 6.728 | 3 | candidate (single event: one transit carries 67% of the SNR²) |
| 48.70106 d | 1514 | 5.79 | 6.723 | 6 | candidate (single event: one transit carries 59% of the SNR²) |
| 72.11205 d | 2036 | 4.48 | 6.718 | 4 | candidate (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 0, 3.2σ; another planet's transit or a gap's edge?)) |
| 97.5781 d | 2658 | 6.82 | 6.65 | 2 | candidate (single event: one transit carries 82% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1993 b subtracted; 65,080 points over 1470.42 d, white noise 148.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.77. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7510091 d | 13.07 | 5.15 | 7.571 | 1800 | threshold |
| 4.440997 d | 24.63 | 8.3 | 7.51 | 304 | threshold |
| 2.220454 d | 31.35 | 1.67 | 6.178 | 591 | candidate |
| 1.502037 d | 14.54 | 4.96 | 5.828 | 899 | alias |
| 18.70947 d | 61.54 | 3.32 | 5.828 | 74 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

