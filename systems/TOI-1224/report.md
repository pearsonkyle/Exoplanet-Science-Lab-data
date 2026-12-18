# TOI-1224

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 299798795 | 10 | 2 min | 161,480 | 2458325 to 2460907 |

## TOI-1224 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 57 | folded (SNR 10.1) | — | 0.04850 +0.00261 −0.00270 | 89.50 +0.34 −0.47 | 0.172 +0.159 −0.119 | 19.75 +0.53 −0.53 | 1.662 +0.047 −0.064 | 2352 +260 −255 | ok, 57 windows |

TESS: too shallow to time transit by transit; all 67 transits folded at one period: T0 2459614.60545 ± 0.00105, P 4.1782604 ± 0.00000706 d, 2690 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 7.841 +0.534 −0.491 g/cm³, every a/R★ from it): Rp/R★ 0.04774 +0.00369 −0.00341, i 89.39 +0.43 −0.53°, b 0.205 +0.180 −0.146, a/R★ 19.34 +0.43 −0.41.

**Transits and velocities in one fit** (44 velocities: Gaia RVS, 44): the sets are too coarse for this planet: K < 1370 m/s, mass < 5.95 M Jup (95%), e held.

![TOI-1224 b folded, TESS](figures/TOI-1224_b_tess_fold.svg)

## TOI-1224 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | 8 | 8.27 | 0.07034 +0.00189 −0.00170 | 89.85 +0.10 −0.14 | 0.134 +0.124 −0.093 | 51.41 +1.08 −1.12 | 2.819 +0.056 −0.065 | 4947 +270 −236 | ok, 8 windows |

**All missions on one line:** 8 times over 5.1 yr; T0 2459155.350000 ± 0.001630, P 17.94546169 ± 4.4e-5 d; χ²ᵣ 0.679, scatter 4.973 min (median error 8.27 min). No flag.

Period change (not significant): 7921 ± 5450 ms/yr (ΔBIC -0.03354).

![O − C of TOI-1224 c](figures/TOI-1224_c_oc.svg)

**All 2 planets of the star in one fit** (TESS; one stellar density, 7.841 +0.534 −0.491 g/cm³, every a/R★ from it): Rp/R★ 0.07044 +0.00168 −0.00174, i 89.84 +0.11 −0.14°, b 0.143 +0.118 −0.101, a/R★ 51.11 +1.13 −1.09.

**Transits and velocities in one fit** (45 velocities: Gaia RVS, 45): the sets are too coarse for this planet: K < 1116 m/s, mass < 7.736 M Jup (95%), e held.

![TOI-1224 c folded, TESS](figures/TOI-1224_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1224 b, TOI-1224 c subtracted; 160,540 points over 2581.66 d, white noise 2420 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.74. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.22958 d | 1722 | 4.85 | 14.48 | 190 | threshold |
| 0.6147823 d | 909.4 | 6.45 | 12.22 | 382 | alias (odd/even depths differ by 8.5σ; odd/even depths differ by 8.6σ (1573 and 295 ppm): an eclipsing binary at 1.2296 d?) |
| 2.45916 d | 1519 | 7.27 | 10.75 | 95 | alias (secondary eclipse at phase 0.513, 92% of the transit's depth (SNR 9.9): a companion that bright is a star (eclipsing binary)) |
| 3.688779 d | 1740 | 5.93 | 9.068 | 63 | alias (secondary eclipse at phase 0.681, 94% of the transit's depth (SNR 8.6): a companion that bright is a star (eclipsing binary)) |
| 4.918271 d | 1712 | 7.09 | 8.534 | 48 | alias (secondary eclipse at phase 0.250, 92% of the transit's depth (SNR 8.0): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

