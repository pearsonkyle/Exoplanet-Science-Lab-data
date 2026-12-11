# HATS-41

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 53750200 | 6 | 30 min, 2 min | 63,962 | 2458468 to 2461318 |

## HATS-41 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 34 | 29 | 5.27 | 0.07480 +0.00199 −0.00184 | 80.08 +1.33 −1.11 | 0.850 +0.027 −0.044 | 7.30 +0.69 −0.54 | 2.151 +0.064 −0.066 | 5596 +302 −271 | ok, 29 windows |

**All missions on one line:** 29 times over 7.8 yr; T0 2459819.355600 ± 0.000644, P 4.19366375 ± 2.6e-6 d; χ²ᵣ 0.5881, scatter 4.361 min (median error 5.27 min). No flag.

No period stands out in the O − C.

Period change (not significant): -13.71 ± 242 ms/yr (ΔBIC 3.364).

![O − C of HATS-41 b](figures/HATS-41_b_oc.svg)

![HATS-41 b folded, TESS](figures/HATS-41_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-41 b subtracted; 63,483 points over 2849.93 d, white noise 3777 ppm; periods 0.5 to 81.878 d; the periodogram's noise floor is SNR 5.72. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.304411 d | 673.5 | 1.11 | 6.17 | 41 | unstable |
| 70.2874 d | 1371 | 5.06 | 6.114 | 3 | candidate |
| 1.016661 d | 551.2 | 0.697 | 6.099 | 85 | candidate |
| 4.055312 d | 383 | 4.72 | 5.789 | 33 | residue |
| 6.827241 d | 862.4 | 1.58 | 5.636 | 18 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

