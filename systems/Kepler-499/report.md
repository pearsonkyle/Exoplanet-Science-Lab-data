# Kepler-499

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271430916 | 4 | 2 min | 74,626 | 2460313 to 2460559 |
| Kepler | kplr008107225 | 18 | 29 min, 59 s | 227,618 | 2454965 to 2456424 |

## Kepler-499 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 3.24) | — | — | — | — | — | — | — | not run |
| Kepler | 214 | folded (SNR 69) | — | 0.02447 +0.00056 −0.00055 | 87.22 +0.26 −0.24 | 0.695 +0.031 −0.039 | 14.31 +0.65 −0.56 | 2.267 +0.031 −0.032 | 599 +28 −27 | ok, 93 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.24; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 236 transits folded at one period: T0 2455693.41434 ± 0.00178, P 5.6325317 ± 0.0000237 d, 571 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-499 b folded, Kepler](figures/Kepler-499_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-499 b subtracted; 74,310 points over 246.344 d, white noise 13840 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 4.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.821192 d | 8082 | 0.248 | 6.148 | 21 | candidate |
| 18.87511 d | 4698 | 2.36 | 5.654 | 5 | candidate (single event: one transit carries 52% of the SNR²) |
| 11.45261 d | 3797 | 1.78 | 5.302 | 9 | candidate (single event: one transit carries 50% of the SNR²) |
| 3.768028 d | 1661 | 3.15 | 5.296 | 27 | alias |
| 3.035875 d | 2075 | 1.53 | 5.126 | 35 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-499 b subtracted; 227,105 points over 1459.45 d, white noise 226.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.12725 d | 106.6 | 0.959 | 6.09 | 10 | alias |
| 3.724518 d | 71.91 | 0.612 | 5.873 | 33 | alias |
| 0.9413152 d | 39.88 | 0.479 | 5.693 | 124 | alias |
| 0.590124 d | 40.58 | 0.284 | 5.622 | 198 | alias |
| 0.5459194 d | 33.89 | 0.356 | 5.465 | 216 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

