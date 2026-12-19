# GJ 436

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138819293 | 2 | 2 min | 29,555 | 2458900 to 2459664 |

## GJ 436 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | 14 | 0.352 | 0.08291 +0.00066 −0.00064 | 86.41 +0.11 −0.10 | 0.855 +0.008 −0.009 | 13.61 +0.27 −0.24 | 1.001 +0.007 −0.007 | 6873 +110 −106 | ok, 14 windows |

**All missions on one line:** 14 times over 2.1 yr; T0 2459290.969035 ± 0.000071, P 2.64389738 ± 5.1e-7 d; χ²ᵣ 1.238, scatter 0.3646 min (median error 0.352 min). No flag.

No period stands out in the O − C.

Period change (not significant): -2803 ± 1910 ms/yr (ΔBIC -0.01944).

![O − C of GJ 436 b](figures/GJ_436_b_oc.svg)

**Transits and velocities in one fit** (690 velocities: HIRES pre-2004, 69; HIRES post-2004, 250; HARPS pre-2015, 154; SOPHIE · SOPHIE DRS 3.1 (HR), 7; HIRES post-2004 · CLS, 22; CARMENES VIS, 94; ESPRESSO18 SINGLEHR21 · DRS 3.3.10, 73; HARPS post-2015, 21; left out as too coarse for this planet: HARPS03 · DRS 3.3.6 · DACE, SOPHIE · SOPHIE DRS 3.1b (HR), SOPHIE HRc · SOPHIE DRS 3.1b (HRc), Gaia RVS): K 17.17 +0.18 −0.18 m/s, mass 0.0746 +0.0032 −0.0031 M Jup (23.7 M⊕), e 0.161 +0.006 −0.006, ω 326.8 +3.1 −2.4°. The catalogue: K 17.09 m/s, 0.07 M Jup, e 0.13827.

![GJ 436 b folded, TESS](figures/GJ_436_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** GJ 436 b subtracted; 29,432 points over 764.358 d, white noise 526.7 ppm; periods 0.5 to 32.207 d; the periodogram's noise floor is SNR 4.46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.58536 d | 209.5 | 0.353 | 5.567 | 25 | candidate |
| 6.437105 d | 378.7 | 0.456 | 5.542 | 6 | candidate |
| 1.501639 d | 190.4 | 0.39 | 5.537 | 27 | candidate |
| 1.144594 d | 96.34 | 1.01 | 5.215 | 37 | candidate |
| 0.5519365 d | 100.5 | 0.403 | 4.905 | 74 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

