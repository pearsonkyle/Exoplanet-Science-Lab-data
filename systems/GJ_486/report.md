# GJ 486

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 390651552 | 2 | 2 min | 23,974 | 2458930 to 2459692 |

## GJ 486 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 24 | 24 | 1.37 | 0.03741 +0.00055 −0.00058 | 87.34 +0.62 −0.53 | 0.468 +0.071 −0.093 | 10.11 +0.48 −0.42 | 1.028 +0.011 −0.010 | 1400 +41 −43 | ok, 24 windows |

**All missions on one line:** 24 times over 2.1 yr; T0 2459429.980570 ± 0.000203, P 1.46712137 ± 8.5e-7 d; χ²ᵣ 1.2, scatter 1.513 min (median error 1.37 min). No flag.

No period stands out in the O − C.

Period change (not significant): 5561 ± 3360 ms/yr (ΔBIC -0.11).

![O − C of GJ 486 b](figures/GJ_486_b_oc.svg)

**Transits and velocities in one fit** (135 velocities: HIRES pre-2004, 17; HARPS pre-2015, 11; HIRES post-2004, 9; CARMENES VIS, 67; ESPRESSO19 SINGLEHR11 · DRS 3.3.10, 31; left out as too coarse for this planet: SOPHIE HE · SOPHIE DRS 3.1 (HE), Gaia RVS, HIRES post-2004 · CLS, ESPRESSO19 SINGLEHR21 · DRS 3.3.10): K 2.85 +0.31 −0.35 m/s, mass 0.0073 +0.0008 −0.0009 M Jup (2.3 M⊕), e 0.058 +0.059 −0.041 (consistent with zero: under 0.15 at 95%). The catalogue: K 3.389 m/s, 0.00871539 M Jup, e 0.00086.

![GJ 486 b folded, TESS](figures/GJ_486_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** GJ 486 b subtracted; 23,831 points over 761.278 d, white noise 621.9 ppm; periods 0.5 to 26.371 d; the periodogram's noise floor is SNR 4.53. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.669591 d | 522.2 | 0.496 | 6.007 | 5 | candidate |
| 2.955722 d | 151.6 | 2.26 | 5.674 | 12 | alias |
| 0.7207088 d | 197.5 | 0.307 | 5.475 | 48 | candidate |
| 1.587303 d | 251.2 | 0.385 | 5.452 | 23 | alias |
| 4.764998 d | 420.7 | 0.362 | 5.356 | 8 | candidate (single event: one transit carries 54% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

