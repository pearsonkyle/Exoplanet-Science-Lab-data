# Kepler-368

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63066763 | 8 | 30 min, 10 min, 2 min | 66,278 | 2458683 to 2460533 |
| Kepler | kplr009022166 | 10 | 29 min | 33,917 | 2454954 to 2456424 |

## Kepler-368 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 5.13) | — | — | — | — | — | — | — | not run |
| Kepler | 27 | 24 | 23.3 | 0.01482 +0.00036 −0.00034 | 88.77 +0.37 −0.29 | 0.408 +0.079 −0.111 | 19.09 +0.78 −0.71 | 9.982 +0.180 −0.161 | 220 +11 −10 | ok, 24 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.13; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 24 times over 3.9 yr; T0 2455700.057001 ± 0.005620, P 26.84777227 ± 3.7e-4 d; χ²ᵣ 3.07, scatter 42.4 min (median error 23.3 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -13810 ± 69500 ms/yr (ΔBIC 3.057).

![O − C of Kepler-368 b](figures/Kepler-368_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-368 b folded, Kepler](figures/Kepler-368_b_kepler_fold.svg)

## Kepler-368 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 1.77) | — | — | — | — | — | — | — | not run |
| Kepler | 9 | 9 | 11.5 | 0.02012 +0.00049 −0.00052 | 88.66 +0.07 −0.06 | 0.860 +0.012 −0.015 | 36.66 +1.47 −1.26 | 8.285 +0.169 −0.150 | 405 +20 −21 | ok, 9 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.77; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 9 times over 3.0 yr; T0 2455736.327973 ± 0.003440, P 72.38246950 ± 8.5e-4 d; χ²ᵣ 1.53, scatter 17.82 min (median error 11.5 min). No flag.

Period change (not significant): 85860 ± 174000 ms/yr (ΔBIC 1.823).

![O − C of Kepler-368 c](figures/Kepler-368_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-368 c folded, Kepler](figures/Kepler-368_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-368 b, Kepler-368 c subtracted; 65,889 points over 1849.77 d, white noise 2902 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.32254 d | 15190 | 1.34 | 13.95 | 1 |  (1 transit with data) |
| 85.24001 d | 11680 | 1.53 | 11.26 | 1 |  (1 transit with data) |
| 47.50311 d | 6121 | 2.64 | 10.07 | 2 | alias (single event: one transit carries 70% of the SNR²) |
| 89.06834 d | 6106 | 2.64 | 10.06 | 2 | alias (single event: one transit carries 70% of the SNR²) |
| 99.6993 d | 7193 | 1.91 | 9.656 | 2 | candidate (single event: one transit carries 65% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-368 b, Kepler-368 c subtracted; 33,813 points over 1470.42 d, white noise 116.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.94. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.01114 d | 78.77 | 8.77 | 5.686 | 8 | unstable |
| 19.51872 d | 41.88 | 6.26 | 5.578 | 37 | candidate |
| 4.592939 d | 35.19 | 1.71 | 5.152 | 150 | candidate |
| 9.376685 d | 38.83 | 3.17 | 5.121 | 72 | candidate |
| 9.128203 d | 47.47 | 2.03 | 5.11 | 69 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

