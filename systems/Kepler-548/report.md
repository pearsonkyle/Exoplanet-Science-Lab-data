# Kepler-548

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 269269546 | 7 | 2 min | 126,783 | 2459420 to 2460559 |
| Kepler | kplr009115800 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-548 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 38 | folded (SNR 24.1) | — | 0.14304 +0.00383 −0.00382 | 87.03 +0.32 −0.32 | 0.671 +0.041 −0.046 | 12.92 +0.59 −0.60 | 2.442 +0.070 −0.064 | 20461 +1109 −1078 | ok, 38 windows |
| Kepler | 300 | 299 | 0.785 | 0.12402 +0.00078 −0.00083 | 86.88 +0.12 −0.11 | 0.684 +0.015 −0.016 | 12.59 +0.19 −0.18 | 2.416 +0.009 −0.009 | 15381 +194 −206 | ok, 299 windows |

TESS: too shallow to time transit by transit; all 45 transits folded at one period: T0 2459990.06475 ± 0.00173, P 4.4542240 ± 0.0000234 d, 18900 ppm in the fold.

**All missions on one line:** 299 times over 4.0 yr; T0 2455678.403546 ± 0.000031, P 4.45419427 ± 3.3e-7 d; χ²ᵣ 0.998, scatter 0.8301 min (median error 0.785 min). No flag.

No period stands out in the O − C.

Period change (not significant): -17.97 ± 56.2 ms/yr (ΔBIC 5.598).

![O − C of Kepler-548 b](figures/Kepler-548_b_oc.svg)

**Velocities:** no velocities.

**Long baseline:** 300 times over 13.24 yr (Kepler 299, TESS 1): dP/dt -47.25 ± 47.6 ms/yr (ΔBIC 4.717). No flag.

![All published times of Kepler-548 b](figures/Kepler-548_b_baseline.svg)

![Kepler-548 b folded, TESS](figures/Kepler-548_b_tess_fold.svg)

![Kepler-548 b folded, Kepler](figures/Kepler-548_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-548 b subtracted; 126,296 points over 1139.22 d, white noise 34200 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 5.81. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.58517 d | 14040 | 2.08 | 5.82 | 4 | candidate |
| 2.298215 d | 4362 | 0.871 | 5.284 | 75 | candidate |
| 1.172676 d | 2665 | 1.16 | 5.243 | 150 | candidate |
| 2.702055 d | 6750 | 0.348 | 4.897 | 67 | candidate |
| 6.18453 d | 5579 | 1.28 | 4.882 | 27 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-548 b subtracted; 64,670 points over 1459.45 d, white noise 436.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.18514 d | 158.3 | 1.75 | 6.493 | 106 | candidate |
| 44.52435 d | 196.3 | 3.46 | 6.122 | 31 | candidate |
| 1.522588 d | 93.43 | 0.41 | 5.334 | 0 |  (0 transits with data) |
| 3.119467 d | 73.01 | 1.22 | 5.056 | 177 | alias |
| 2.962148 d | 105 | 0.547 | 4.989 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

