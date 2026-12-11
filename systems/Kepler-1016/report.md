# Kepler-1016

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271164596 | 2 | 2 min | 35,230 | 2460507 to 2460559 |
| Kepler | kplr009411166 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1016 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 25 | not recovered (fold SNR 3.07) | — | — | — | — | — | — | — | not run |
| Kepler | 689 | folded (SNR 37.7) | — | 0.01731 +0.00080 −0.00070 | 86.74 +2.14 −2.47 | 0.380 +0.209 −0.239 | 6.66 +0.50 −0.74 | 2.108 +0.066 −0.046 | 300 +28 −24 | ok, 177 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.07; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 735 transits folded at one period: T0 2455694.33361 ± 0.00177, P 1.9545223 ± 0.00000823 d, 327 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1016 b folded, Kepler](figures/Kepler-1016_b_kepler_fold.svg)

## Kepler-1016 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.35) | — | — | — | — | — | — | — | not run |
| Kepler | 12 | 12 | 10.4 | 0.03407 +0.00073 −0.00067 | 89.84 +0.11 −0.13 | 0.238 +0.173 −0.164 | 87.09 +2.48 −5.23 | 9.322 +0.123 −0.123 | 1160 +51 −45 | ok, 12 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.35; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 12 times over 3.5 yr; T0 2455697.031610 ± 0.002830, P 105.65486892 ± 7.5e-4 d; χ²ᵣ 2.17, scatter 28.31 min (median error 10.4 min). No flag.

No period stands out in the O − C.

Period change (not significant): -85500 ± 149000 ms/yr (ΔBIC 1.773).

![O − C of Kepler-1016 c](figures/Kepler-1016_c_oc.svg)

![Kepler-1016 c folded, Kepler](figures/Kepler-1016_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1016 b, Kepler-1016 c subtracted; 35,042 points over 52.654 d, white noise 27810 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.01. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.0944 d | 20930 | 1.28 | 5.774 | 2 | candidate (single event: one transit carries 63% of the SNR²) |
| 1.339585 d | 4943 | 1.02 | 4.978 | 35 | candidate |
| 3.925736 d | 8544 | 1.04 | 4.926 | 12 | alias |
| 0.96304 d | 3856 | 1.07 | 4.886 | 52 | candidate |
| 0.6699664 d | 2620 | 1.62 | 4.828 | 74 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1016 b, Kepler-1016 c subtracted; 64,565 points over 1459.45 d, white noise 409 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.291979 d | 117.4 | 0.732 | 5.463 | 0 |  (0 transits with data) |
| 1.600959 d | 112.7 | 0.266 | 5.217 | 0 |  (0 transits with data) |
| 0.5785456 d | 50.8 | 0.456 | 5.098 | 0 |  (0 transits with data) |
| 0.5871845 d | 56.36 | 0.35 | 4.921 | 0 |  (0 transits with data) |
| 1.544428 d | 79.13 | 0.449 | 4.825 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

