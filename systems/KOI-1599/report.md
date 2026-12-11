# KOI-1599

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 170647523 | 4 | 2 min | 74,112 | 2460313 to 2460559 |
| Kepler | kplr005474613 | 22 | 29 min, 59 s | 471,034 | 2454965 to 2456424 |

## KOI-1599.01

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.56) | — | — | — | — | — | — | — | not run |
| Kepler | 61 | folded (SNR 14.4) | — | 0.01457 +0.00053 −0.00051 | 89.72 +0.19 −0.30 | 0.148 +0.152 −0.101 | 30.29 +1.53 −1.36 | 5.126 +0.234 −0.296 | 212 +16 −15 | ok, 61 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.56; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 65 transits folded at one period: T0 2455687.45242 ± 0.00376, P 20.4060915 ± 0.000182 d, 230 ppm in the fold.

**Timing:** no transit could be timed one by one.

![KOI-1599.01 folded, Kepler](figures/KOI-1599.01_kepler_fold.svg)

## KOI-1599.02

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.06) | — | — | — | — | — | — | — | not run |
| Kepler | 87 | folded (SNR 17.4) | — | 0.01695 +0.00069 −0.00066 | 88.48 +0.24 −0.22 | 0.665 +0.057 −0.074 | 25.07 +1.52 −1.47 | 3.199 +0.125 −0.123 | 287 +24 −22 | ok, 87 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.06; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 95 transits folded at one period: T0 2455695.60810 ± 0.00272, P 13.6170205 ± 0.0000878 d, 274 ppm in the fold.

**Timing:** no transit could be timed one by one.

![KOI-1599.02 folded, Kepler](figures/KOI-1599.02_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KOI-1599.01, KOI-1599.02 subtracted; 73,782 points over 246.345 d, white noise 39270 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.448919 d | 8459 | 2.79 | 5.436 | 12 | candidate (single event: one transit carries 50% of the SNR²) |
| 21.03999 d | 8533 | 5.71 | 5.409 | 5 | unstable |
| 0.5111112 d | 2439 | 2.07 | 5.339 | 200 | alias |
| 1.769961 d | 9113 | 0.451 | 5.265 | 58 | candidate |
| 1.024995 d | 2415 | 3.5 | 5.194 | 102 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** KOI-1599.01, KOI-1599.02 subtracted; 469,719 points over 1459.46 d, white noise 341.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.41542 d | 121.9 | 3.48 | 6.84 | 60 | residue (inconsistent depths: χ²/dof 1.9) |
| 45.60207 d | 209.4 | 2.46 | 6.582 | 27 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 25, 9.2σ; another planet's transit or a gap's edge?)) |
| 44.2364 d | 151.6 | 4.13 | 6.375 | 28 | alias (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 25, 8.2σ; another planet's transit or a gap's edge?)) |
| 40.83069 d | 162.5 | 3.02 | 6.045 | 30 | residue |
| 8.195351 d | 141 | 0.751 | 5.679 | 36 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

