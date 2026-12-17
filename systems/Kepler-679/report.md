# Kepler-679

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27766596 | 4 | 2 min | 67,586 | 2460368 to 2460584 |
| Kepler | kplr012070811 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-679 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.63) | — | — | — | — | — | — | — | not run |
| Kepler | 107 | folded (SNR 29.1) | — | 0.02611 +0.00053 −0.00057 | 89.73 +0.19 −0.26 | 0.130 +0.120 −0.091 | 26.88 +0.70 −0.75 | 3.570 +0.078 −0.082 | 681 +28 −29 | ok, 106 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.63; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 117 transits folded at one period: T0 2455693.39321 ± 0.00298, P 12.3936482 ± 0.0000876 d, 716 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-679 b folded, Kepler](figures/Kepler-679_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-679 b subtracted; 67,260 points over 216.64 d, white noise 35560 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 4.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.120062 d | 5915 | 0.76 | 6.13 | 82 | candidate |
| 19.12895 d | 18430 | 1.16 | 5.938 | 5 | candidate |
| 6.564877 d | 16130 | 0.483 | 5.779 | 15 | candidate |
| 1.343337 d | 5476 | 0.883 | 5.658 | 70 | candidate |
| 2.24097 d | 5966 | 1.24 | 5.593 | 41 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-679 b subtracted; 64,599 points over 1459.45 d, white noise 583 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.69715 d | 362.8 | 0.531 | 6.162 | 0 |  (0 transits with data) |
| 1.668556 d | 68.75 | 2.07 | 5.972 | 802 | candidate |
| 8.282954 d | 199.7 | 1.06 | 5.633 | 30 | alias |
| 1.298131 d | 117.3 | 0.437 | 5.284 | 0 |  (0 transits with data) |
| 3.337082 d | 82.2 | 2.23 | 5.256 | 404 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

