# Kepler-564

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272838324 | 2 | 2 min | 32,340 | 2460507 to 2460559 |
| Kepler | kplr009844088 | 14 | 29 min | 51,732 | 2454965 to 2456424 |

## Kepler-564 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 4.13) | — | — | — | — | — | — | — | not run |
| Kepler | 288 | 284 | 3.09 | 0.04873 +0.00050 −0.00058 | 85.96 +0.36 −0.31 | 0.741 +0.026 −0.035 | 10.52 +0.50 −0.43 | 2.028 +0.021 −0.019 | 2375 +49 −56 | ok, 284 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.13; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 284 times over 4.0 yr; T0 2455608.035848 ± 0.000133, P 3.75083312 ± 1.2e-6 d; χ²ᵣ 1.06, scatter 3.306 min (median error 3.09 min). No flag.

No period stands out in the O − C.

Period change (not significant): -5.697 ± 198 ms/yr (ΔBIC 5.648).

![O − C of Kepler-564 b](figures/Kepler-564_b_oc.svg)

**Velocities:** no velocities.

![Kepler-564 b folded, Kepler](figures/Kepler-564_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-564 b subtracted; 32,164 points over 52.6541 d, white noise 17690 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7164371 d | 3659 | 0.494 | 5.628 | 61 | candidate |
| 0.5113193 d | 3401 | 0.406 | 5.588 | 85 | candidate |
| 1.022597 d | 4718 | 0.397 | 5.496 | 44 | alias |
| 1.295472 d | 3555 | 0.73 | 5.139 | 37 | candidate |
| 0.6477943 d | 2843 | 0.587 | 5.093 | 70 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-564 b subtracted; 51,559 points over 1459.45 d, white noise 271.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.78. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 53.31161 d | 177.8 | 2.52 | 5.247 | 18 | candidate |
| 40.542 d | 190.3 | 1.39 | 5.179 | 21 | candidate |
| 59.70586 d | 245 | 1.26 | 5.16 | 11 | candidate |
| 27.13399 d | 83.14 | 3.7 | 4.644 | 41 | candidate |
| 47.13188 d | 122.9 | 2.64 | 4.092 | 21 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

