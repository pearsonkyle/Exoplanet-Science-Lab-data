# Kepler-655

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273044848 | 8 | 30 min, 10 min, 2 min | 78,636 | 2458683 to 2460559 |
| Kepler | kplr009965439 | 15 | 29 min, 59 s | 78,484 | 2454954 to 2456424 |

## Kepler-655 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.06) | — | — | — | — | — | — | — | not run |
| Kepler | 24 | 23 | 11.8 | 0.02021 +0.00032 −0.00035 | 89.56 +0.18 −0.12 | 0.370 +0.084 −0.141 | 48.15 +2.13 −2.03 | 6.998 +0.084 −0.080 | 408 +13 −14 | ok, 23 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.06; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 23 times over 3.8 yr; T0 2455582.871116 ± 0.001640, P 46.40632339 ± 1.8e-4 d; χ²ᵣ 0.8374, scatter 11.39 min (median error 11.8 min). No flag.

No period stands out in the O − C.

Period change (not significant): -59790 ± 31400 ms/yr (ΔBIC -0.4849).

![O − C of Kepler-655 b](figures/Kepler-655_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-655 b folded, Kepler](figures/Kepler-655_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-655 b subtracted; 78,224 points over 1875.84 d, white noise 6282 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.69. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 42.2528 d | 7538 | 1.47 | 7.018 | 3 | unstable |
| 67.14171 d | 6550 | 1.62 | 6.998 | 4 | candidate (single event: one transit carries 53% of the SNR²) |
| 63.67106 d | 4210 | 4.45 | 6.812 | 3 | candidate |
| 80.79915 d | 7832 | 3.74 | 6.803 | 2 | candidate (single event: one transit carries 53% of the SNR²) |
| 89.52538 d | 6789 | 1.76 | 6.751 | 3 | candidate (single event: one transit carries 54% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-655 b subtracted; 78,222 points over 1470.42 d, white noise 138.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.41869 d | 69.56 | 1.44 | 5.448 | 45 | candidate |
| 6.732979 d | 53.26 | 0.795 | 5.406 | 3 | alias |
| 11.11707 d | 83.33 | 0.534 | 5.264 | 2 | candidate |
| 59.22444 d | 81.91 | 3.03 | 5.04 | 15 | candidate |
| 30.86341 d | 60.57 | 2.36 | 4.988 | 35 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

