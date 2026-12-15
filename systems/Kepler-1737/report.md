# Kepler-1737

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272842268 | 2 | 2 min | 32,096 | 2460507 to 2460559 |
| Kepler | kplr010354039 | 14 | 29 min | 51,731 | 2454965 to 2456424 |

## Kepler-1737 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.89) | — | — | — | — | — | — | — | not run |
| Kepler | 16 | 16 | 6.94 | 0.05015 +0.00185 −0.00239 | 89.34 +0.14 −0.11 | 0.768 +0.046 −0.083 | 66.54 +8.70 −5.87 | 5.305 +0.158 −0.146 | 2515 +189 −234 | ok, 16 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.89; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 16 times over 3.5 yr; T0 2455709.937160 ± 0.001380, P 64.61743421 ± 2.2e-4 d; χ²ᵣ 1.298, scatter 7.385 min (median error 6.94 min). No flag.

No period stands out in the O − C.

Period change (not significant): 45340 ± 39300 ms/yr (ΔBIC 1.041).

![O − C of Kepler-1737 b](figures/Kepler-1737_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1737 b folded, Kepler](figures/Kepler-1737_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1737 b subtracted; 31,906 points over 52.6542 d, white noise 35390 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.130171 d | 9884 | 0.446 | 5.738 | 39 | candidate |
| 0.5651121 d | 6841 | 0.422 | 5.465 | 78 | alias |
| 13.4851 d | 24350 | 0.674 | 5.455 | 4 | candidate |
| 19.62553 d | 19230 | 1.35 | 5.408 | 3 | candidate (single event: one transit carries 56% of the SNR²) |
| 3.375142 d | 9948 | 1 | 5.189 | 14 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1737 b subtracted; 51,568 points over 1459.45 d, white noise 418.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 52.22224 d | 338.2 | 1.24 | 5.391 | 13 | alias |
| 17.09238 d | 172.8 | 1.59 | 5.093 | 58 | candidate |
| 34.5653 d | 235 | 1.65 | 4.968 | 28 | alias |
| 7.286685 d | 102.8 | 1.72 | 4.901 | 142 | candidate |
| 49.16113 d | 312.1 | 1.2 | 4.812 | 12 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

