# Kepler-115

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273383120 | 9 | 30 min, 10 min, 2 min | 84,829 | 2458683 to 2460559 |
| Kepler | kplr008972058 | 25 | 29 min, 59 s | 600,877 | 2454954 to 2456424 |

## Kepler-115 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 95 | not recovered (fold SNR 2.49) | — | — | — | — | — | — | — | not run |
| Kepler | 497 | folded (SNR 17.2) | — | 0.00650 +0.00100 −0.00093 | 85.58 +2.90 −3.35 | 0.475 +0.336 −0.302 | 6.01 +1.29 −0.71 | 2.580 +0.550 −0.933 | 42 +14 −11 | ok, 79 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.49; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 553 transits folded at one period: T0 2455688.82347 ± 0.00128, P 2.4036419 ± 0.00000725 d, 70 ppm in the fold.

Kepler fit: 79 of 157 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

![Kepler-115 b folded, Kepler](figures/Kepler-115_b_kepler_fold.svg)

## Kepler-115 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 25 | part by part | — | 0.04522 +0.00225 −0.00227 | 88.45 +1.01 −1.05 | 0.449 +0.195 −0.276 | 16.43 +1.54 −2.27 | 4.112 +0.134 −0.161 | 2045 +209 −200 | ok, 26 windows |
| Kepler | 133 | 123 | 9.49 | 0.01992 +0.00071 −0.00045 | 88.43 +1.04 −1.14 | 0.420 +0.205 −0.265 | 15.31 +1.32 −2.13 | 4.174 +0.063 −0.049 | 397 +29 −18 | ok, 62 windows |

TESS: too shallow to time transit by transit; each part searched for its local period and phase: T0 2458727.61585 ± null, P 9.3151006 ± 0.00222 d, 1250 ppm in the fold.

Kepler fit: 62 of 123 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 123 times over 4.0 yr; T0 2455689.010634 ± 0.000553, P 8.99088972 ± 1.3e-5 d; χ²ᵣ 0.8413, scatter 10.3 min (median error 9.49 min). No flag.

No period stands out in the O − C.

Period change (not significant): -597.5 ± 2210 ms/yr (ΔBIC 4.739).

![O − C of Kepler-115 c](figures/Kepler-115_c_oc.svg)

![Kepler-115 c folded, TESS](figures/Kepler-115_c_tess_fold.svg)

![Kepler-115 c folded, Kepler](figures/Kepler-115_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-115 b, Kepler-115 c subtracted; 84,326 points over 1874.38 d, white noise 4452 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.97. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.20688 d | 194000 | 0.326 | 55.05 | 0 | residue (0 transits with data) |
| 92.72712 d | 187000 | 0.326 | 54.23 | 0 | residue (0 transits with data) |
| 61.81808 d | 187000 | 0.326 | 54.23 | 0 | residue (0 transits with data) |
| 97.96719 d | 106800 | 0.326 | 42.52 | 0 | residue (0 transits with data) |
| 79.15618 d | 102900 | 0.326 | 41.67 | 0 | residue (0 transits with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-115 b, Kepler-115 c subtracted; 599,435 points over 1470.42 d, white noise 150.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.148311 d | 38.42 | 0.577 | 6.249 | 180 | alias |
| 2.173888 d | 31.5 | 0.828 | 6.164 | 177 | alias |
| 46.32747 d | 65.98 | 3.88 | 6.071 | 27 | alias |
| 1.400358 d | 27.69 | 0.625 | 5.816 | 269 | alias (one transit deviates (epoch 313, 4.2σ; another planet's transit or a gap's edge?)) |
| 1.587078 d | 24.54 | 0.777 | 5.391 | 240 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

