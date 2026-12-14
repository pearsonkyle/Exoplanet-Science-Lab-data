# Kepler-1254

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48506710 | 3 | 2 min | 45,720 | 2460480 to 2460559 |
| Kepler | kplr011125613 | 14 | 29 min | 51,502 | 2454965 to 2456424 |

## Kepler-1254 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 4.35) | — | — | — | — | — | — | — | not run |
| Kepler | 106 | folded (SNR 14.2) | — | 0.01835 +0.00070 −0.00078 | 88.59 +0.30 −0.24 | 0.593 +0.065 −0.101 | 24.13 +1.60 −1.38 | 2.622 +0.098 −0.081 | 337 +26 −28 | ok, 104 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.35; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 117 transits folded at one period: T0 2455696.74909 ± 0.0023, P 9.9910742 ± 0.0000544 d, 298 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1254 b folded, Kepler](figures/Kepler-1254_b_kepler_fold.svg)

## Kepler-1254 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 2.04) | — | — | — | — | — | — | — | not run |
| Kepler | 297 | folded (SNR 16.5) | — | 0.01713 +0.00509 −0.00418 | 86.64 +1.85 −1.05 | 0.721 +0.199 −0.398 | 12.14 +0.76 −0.65 | 1.611 +0.541 −0.584 | 293 +200 −126 | ok, 13 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.04; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 317 transits folded at one period: T0 2455694.40437 ± 0.00167, P 3.6008476 ± 0.0000143 d, 243 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1254 c folded, Kepler](figures/Kepler-1254_c_kepler_fold.svg)

## Kepler-1254 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 2.86) | — | — | — | — | — | — | — | not run |
| Kepler | 185 | folded (SNR 14.5) | — | 0.01522 +0.00104 −0.00097 | 88.81 +0.78 −0.75 | 0.345 +0.203 −0.225 | 16.45 +0.92 −0.83 | 2.514 +0.176 −0.258 | 232 +33 −29 | ok, 74 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.86; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 200 transits folded at one period: T0 2455694.31486 ± 0.0018, P 5.7271834 ± 0.0000244 d, 256 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1254 d folded, Kepler](figures/Kepler-1254_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1254 b, Kepler-1254 c, Kepler-1254 d subtracted; 45,466 points over 79.3178 d, white noise 22940 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.37233 d | 19060 | 1.28 | 5.868 | 2 | candidate (single event: one transit carries 54% of the SNR²) |
| 19.0759 d | 6998 | 3.95 | 5.667 | 4 | candidate |
| 3.089611 d | 8564 | 0.497 | 5.601 | 21 | alias |
| 1.050318 d | 6431 | 0.296 | 5.523 | 62 | candidate |
| 0.525168 d | 3439 | 0.517 | 5.52 | 124 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1254 b, Kepler-1254 c, Kepler-1254 d subtracted; 51,355 points over 1459.45 d, white noise 432.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 53.52061 d | 255.4 | 3.03 | 6.297 | 23 | candidate |
| 4.55737 d | 63.55 | 3.55 | 5.383 | 240 | candidate |
| 2.943297 d | 73.14 | 1.77 | 5.255 | 353 | candidate |
| 1.936097 d | 111 | 0.501 | 5.198 | 0 |  (0 transits with data) |
| 0.945398 d | 87.95 | 0.388 | 5.189 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

