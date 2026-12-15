# Kepler-175

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159099116 | 3 | 2 min | 48,837 | 2460480 to 2460559 |
| Kepler | kplr008022244 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-175 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.82) | — | — | — | — | — | — | — | not run |
| Kepler | 109 | folded (SNR 38.5) | — | 0.02237 +0.00055 −0.00059 | 88.56 +0.44 −0.35 | 0.475 +0.089 −0.127 | 18.89 +1.17 −0.94 | 4.357 +0.086 −0.108 | 500 +25 −26 | ok, 108 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.82; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 121 transits folded at one period: T0 2455689.84462 ± 0.00366, P 11.9035425 ± 0.000103 d, 484 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-175 b folded, Kepler](figures/Kepler-175_b_kepler_fold.svg)

## Kepler-175 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.68) | — | — | — | — | — | — | — | not run |
| Kepler | 40 | 34 | 21.8 | 0.02542 +0.00055 −0.00054 | 89.57 +0.26 −0.22 | 0.281 +0.129 −0.172 | 37.89 +1.36 −1.74 | 6.745 +0.129 −0.118 | 646 +28 −27 | ok, 34 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.68; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 34 times over 3.7 yr; T0 2455750.234357 ± 0.002200, P 34.03489215 ± 1.8e-4 d; χ²ᵣ 0.9522, scatter 20.48 min (median error 21.8 min). No flag.

No period stands out in the O − C.

Period change (not significant): -39650 ± 31100 ms/yr (ΔBIC 1.9).

![O − C of Kepler-175 c](figures/Kepler-175_c_oc.svg)

**Velocities:** no velocities.

![Kepler-175 c folded, Kepler](figures/Kepler-175_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-175 b, Kepler-175 c subtracted; 48,568 points over 79.318 d, white noise 26830 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.146379 d | 7595 | 1.33 | 5.433 | 11 | candidate |
| 6.249591 d | 10420 | 0.787 | 5.392 | 11 | candidate |
| 4.653253 d | 7052 | 1.12 | 5.306 | 15 | alias |
| 8.079474 d | 6062 | 2.2 | 5.304 | 10 | candidate |
| 9.703082 d | 8120 | 1.55 | 5.197 | 8 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-175 b, Kepler-175 c subtracted; 64,558 points over 1459.45 d, white noise 335.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 52.20606 d | 210.2 | 2.32 | 6.244 | 28 | candidate |
| 16.95096 d | 140.2 | 1.73 | 6.043 | 77 | alias |
| 3.169945 d | 63.62 | 1.16 | 5.213 | 154 | candidate |
| 6.067388 d | 69.51 | 1.84 | 5.175 | 216 | candidate |
| 2.30267 d | 67.19 | 0.724 | 5.117 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

