# Kepler-193

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272496083 | 4 | 2 min | 69,112 | 2460313 to 2460559 |
| Kepler | kplr009782691 | 14 | 29 min | 51,732 | 2454965 to 2456424 |

## Kepler-193 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 3.4) | — | — | — | — | — | — | — | not run |
| Kepler | 94 | folded (SNR 31.4) | — | 0.01870 +0.00044 −0.00044 | 88.76 +0.37 −0.29 | 0.445 +0.081 −0.116 | 20.65 +0.93 −0.99 | 3.868 +0.068 −0.056 | 350 +17 −16 | ok, 94 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.4; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 105 transits folded at one period: T0 2455690.85752 ± 0.00322, P 11.3883460 ± 0.0000869 d, 346 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-193 b folded, Kepler](figures/Kepler-193_b_kepler_fold.svg)

## Kepler-193 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.89) | — | — | — | — | — | — | — | not run |
| Kepler | 23 | 19 | 14.3 | 0.02441 +0.00055 −0.00063 | 89.43 +0.09 −0.09 | 0.554 +0.056 −0.071 | 55.55 +2.53 −2.35 | 6.003 +0.131 −0.126 | 596 +27 −30 | ok, 19 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.89; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 19 times over 3.9 yr; T0 2455481.302106 ± 0.003590, P 50.69829246 ± 4.1e-4 d; χ²ᵣ 2.136, scatter 33.08 min (median error 14.3 min). No flag.

No period stands out in the O − C.

Period change (not significant): 124000 ± 80100 ms/yr (ΔBIC -2.171).

![O − C of Kepler-193 c](figures/Kepler-193_c_oc.svg)

**Velocities:** no velocities.

![Kepler-193 c folded, Kepler](figures/Kepler-193_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-193 b, Kepler-193 c subtracted; 68,742 points over 246.344 d, white noise 18100 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.213144 d | 5097 | 0.367 | 5.459 | 44 | candidate |
| 2.343012 d | 1889 | 2.53 | 5.198 | 44 | candidate |
| 1.258181 d | 2508 | 0.805 | 5.186 | 76 | candidate |
| 3.259264 d | 4124 | 0.781 | 5.182 | 30 | alias |
| 7.885778 d | 7199 | 0.607 | 5.105 | 12 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-193 b, Kepler-193 c subtracted; 51,566 points over 1459.45 d, white noise 258.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.001063 d | 60.78 | 0.235 | 4.713 | 0 |  (0 transits with data) |
| 21.10115 d | 65.02 | 3.65 | 4.42 | 53 | candidate |
| 31.30011 d | 94.97 | 2.53 | 4.339 | 34 | candidate |
| 14.00443 d | 52.74 | 3.88 | 4.33 | 73 | candidate |
| 16.82044 d | 43.04 | 4.48 | 3.59 | 65 |  |

![Periodogram, Kepler](figures/residual_kepler.svg)

