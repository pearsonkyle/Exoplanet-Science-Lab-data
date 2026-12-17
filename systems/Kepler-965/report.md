# Kepler-965

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 274118253 | 9 | 30 min, 10 min, 2 min | 88,050 | 2458683 to 2460559 |
| Kepler | kplr006468138 | 18 | 29 min | 65,266 | 2454954 to 2456424 |

## Kepler-965 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.38) | — | — | — | — | — | — | — | not run |
| Kepler | 9 | 8 | 6.09 | 0.02696 +0.00041 −0.00042 | 89.74 +0.05 −0.05 | 0.468 +0.065 −0.078 | 103.51 +4.18 −4.03 | 9.054 +0.097 −0.099 | 727 +22 −22 | ok, 8 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.38; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 8 times over 2.9 yr; T0 2455686.963953 ± 0.001520, P 134.25174443 ± 6.1e-4 d; χ²ᵣ 1.133, scatter 5.933 min (median error 6.09 min). No flag.

Period change (not significant): 174500 ± 139000 ms/yr (ΔBIC 0.2922).

![O − C of Kepler-965 b](figures/Kepler-965_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-965 b folded, Kepler](figures/Kepler-965_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-965 b subtracted; 87,667 points over 1875.84 d, white noise 5390 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.72042 d | 8358 | 3.03 | 6.622 | 2 | alias (single event: one transit carries 57% of the SNR²) |
| 95.07459 d | 7775 | 3.03 | 6.425 | 2 | candidate (single event: one transit carries 60% of the SNR²) |
| 76.95642 d | 6679 | 2.56 | 6.329 | 2 | candidate (single event: one transit carries 55% of the SNR²) |
| 85.29693 d | 7068 | 3.61 | 6.241 | 2 | candidate (single event: one transit carries 64% of the SNR²) |
| 67.25681 d | 3325 | 5.49 | 6.134 | 5 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-965 b subtracted; 65,012 points over 1470.42 d, white noise 138.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 71.79416 d | 137.4 | 1.25 | 6.059 | 10 | candidate |
| 3.380927 d | 44.3 | 0.544 | 5.851 | 0 |  (0 transits with data) |
| 83.03202 d | 103 | 2.43 | 5.659 | 15 | candidate |
| 11.65554 d | 51.67 | 1.16 | 5.422 | 44 | candidate |
| 17.45812 d | 36.95 | 2.87 | 4.951 | 77 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

