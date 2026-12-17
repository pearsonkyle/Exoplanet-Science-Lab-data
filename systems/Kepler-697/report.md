# Kepler-697

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120042965 | 3 | 2 min | 49,872 | 2460313 to 2460533 |
| Kepler | kplr006022556 | 13 | 29 min | 50,173 | 2454965 to 2456391 |

## Kepler-697 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 2.32) | — | — | — | — | — | — | — | not run |
| Kepler | 278 | 244 | 8.67 | 0.04177 +0.00053 −0.00050 | 89.09 +0.59 −0.90 | 0.151 +0.144 −0.098 | 9.55 +0.17 −0.27 | 3.053 +0.038 −0.035 | 1745 +45 −41 | ok, 244 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.32; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 244 times over 3.9 yr; T0 2455661.635274 ± 0.000418, P 3.70987202 ± 3.5e-6 d; χ²ᵣ 1.286, scatter 10.76 min (median error 8.67 min). No flag.

No period stands out in the O − C.

Period change (not significant): 221 ± 612 ms/yr (ΔBIC 5.33).

![O − C of Kepler-697 b](figures/Kepler-697_b_oc.svg)

**Velocities:** no velocities.

![Kepler-697 b folded, Kepler](figures/Kepler-697_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-697 b subtracted; 49,553 points over 220.278 d, white noise 34520 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 3.82. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.526461 d | 6503 | 1.73 | 9.888 | 131 | threshold (secondary eclipse at phase 0.663, 87% of the transit's depth (SNR 8.6): a companion that bright is a star (eclipsing binary)) |
| 0.7012629 d | 6740 | 1.6 | 8.674 | 99 | threshold |
| 0.877473 d | 6702 | 1.72 | 7.883 | 79 | threshold (secondary eclipse at phase 0.394, 93% of the transit's depth (SNR 7.3): a companion that bright is a star (eclipsing binary)) |
| 1.053904 d | 7864 | 1.44 | 7.853 | 65 | threshold |
| 1.228428 d | 7433 | 1.63 | 7.413 | 59 | threshold |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-697 b subtracted; 50,033 points over 1426.41 d, white noise 599.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.22604 d | 468.9 | 2.21 | 5.127 | 12 | candidate |
| 8.157878 d | 139.9 | 2.21 | 5.116 | 130 | candidate |
| 10.15505 d | 249.7 | 0.872 | 4.956 | 0 |  (0 transits with data) |
| 3.378732 d | 218.4 | 0.356 | 4.952 | 0 |  (0 transits with data) |
| 3.606735 d | 114 | 1.26 | 4.74 | 159 | residue |

![Periodogram, Kepler](figures/residual_kepler.svg)

