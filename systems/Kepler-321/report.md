# Kepler-321

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271046140 | 10 | 30 min, 10 min, 2 min | 91,109 | 2458683 to 2460559 |
| Kepler | kplr008240797 | 18 | 29 min | 65,263 | 2454954 to 2456424 |

## Kepler-321 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 50 | not recovered (fold SNR 3.1) | — | — | — | — | — | — | — | not run |
| Kepler | 278 | folded (SNR 58.8) | — | 0.01309 +0.00023 −0.00023 | 88.27 +0.59 −0.44 | 0.367 +0.079 −0.115 | 12.22 +0.45 −0.43 | 2.905 +0.032 −0.034 | 171 +6 −6 | ok, 270 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.1; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 296 transits folded at one period: T0 2455688.25582 ± 0.00237, P 4.9153756 ± 0.0000274 d, 194 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-321 b folded, Kepler](figures/Kepler-321_b_kepler_fold.svg)

## Kepler-321 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 3.13) | — | — | — | — | — | — | — | not run |
| Kepler | 103 | 93 | 6.28 | 0.02142 +0.00040 −0.00040 | 87.86 +0.09 −0.09 | 0.872 +0.009 −0.012 | 23.38 +0.74 −0.73 | 2.280 +0.039 −0.039 | 459 +17 −17 | ok, 93 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.13; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 93 times over 3.9 yr; T0 2455697.689860 ± 0.000499, P 13.09391188 ± 1.5e-5 d; χ²ᵣ 1.228, scatter 7.182 min (median error 6.28 min). No flag.

No period stands out in the O − C.

Period change (not significant): -2046 ± 2640 ms/yr (ΔBIC 3.794).

![O − C of Kepler-321 c](figures/Kepler-321_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-321 c folded, Kepler](figures/Kepler-321_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-321 b, Kepler-321 c subtracted; 90,691 points over 1875.84 d, white noise 2314 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8984857 d | 559 | 7.48 | 24.69 | 292 | threshold (secondary eclipse at phase 0.450, 61% of the transit's depth (SNR 15.0): a companion that bright is a star (eclipsing binary)) |
| 1.347745 d | 511.9 | 7.83 | 19.22 | 196 | threshold (secondary eclipse at phase 0.363, 87% of the transit's depth (SNR 16.7): a companion that bright is a star (eclipsing binary)) |
| 1.796961 d | 587.6 | 7.23 | 17.84 | 146 | alias (secondary eclipse at phase 0.475, 84% of the transit's depth (SNR 14.9): a companion that bright is a star (eclipsing binary)) |
| 2.695531 d | 622.2 | 6.99 | 15.09 | 100 | alias (secondary eclipse at phase 0.667, 91% of the transit's depth (SNR 13.4): a companion that bright is a star (eclipsing binary)) |
| 2.246223 d | 586.5 | 6.59 | 14.82 | 117 | threshold (secondary eclipse at phase 0.224, 92% of the transit's depth (SNR 13.2): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-321 b, Kepler-321 c subtracted; 65,062 points over 1470.42 d, white noise 91.47 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.35826 d | 58.2 | 3.52 | 7.412 | 38 | threshold (single event: one transit carries 54% of the SNR²; one transit deviates (epoch 22, 8.9σ; another planet's transit or a gap's edge?)) |
| 46.2443 d | 63.19 | 3.74 | 7.173 | 28 | threshold (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 18, 8.7σ; another planet's transit or a gap's edge?)) |
| 7.884768 d | 17.85 | 5.07 | 5.86 | 168 | candidate (inconsistent depths: χ²/dof 1.5) |
| 2.799666 d | 22.61 | 0.758 | 5.123 | 0 |  (0 transits with data) |
| 2.446873 d | 17.22 | 1.14 | 5.11 | 170 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

