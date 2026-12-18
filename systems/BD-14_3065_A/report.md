# BD-14 3065 A

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 293607057 | 5 | 30 min, 10 min, 2 min | 54,024 | 2458545 to 2461099 |

## BD-14 3065 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 28 | 27 | 2.06 | 0.07713 +0.00152 −0.00106 | 81.03 +0.13 −0.20 | 0.908 +0.004 −0.004 | 6.16 +0.07 −0.11 | 2.966 +0.031 −0.028 | 5949 +237 −162 | ok, 27 windows |

**All missions on one line:** 27 times over 7.0 yr; T0 2460149.836082 ± 0.000359, P 4.28897584 ± 1.8e-6 d; χ²ᵣ 1.645, scatter 2.966 min (median error 2.06 min). No flag.

No period stands out in the O − C.

Period change (not significant): -118.1 ± 147 ms/yr (ΔBIC 2.229).

![O − C of BD-14 3065 b](figures/BD-14_3065_b_oc.svg)

**Transits and velocities in one fit** (15 velocities: Gaia RVS, 15): the amplitude is not measured: K < 5156 m/s, mass < 53 M Jup (95%), e 0.273 +0.041 −0.040, ω 79.8 +19.3 −16.9°. The catalogue: K 1210 m/s, 12.37 M Jup, e 0.066.

![BD-14 3065 b folded, TESS](figures/BD-14_3065_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** BD-14 3065 b subtracted; 53,795 points over 2554.18 d, white noise 1254 ppm; periods 0.5 to 76.599 d; the periodogram's noise floor is SNR 4.54. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7876294 d | 216.4 | 3.64 | 6.205 | 144 | alias |
| 1.060967 d | 238.5 | 3.94 | 6.005 | 106 | alias |
| 0.7086951 d | 190.6 | 3.29 | 5.621 | 158 | alias |
| 6.716334 d | 581.5 | 4.24 | 5.381 | 14 | unstable |
| 3.525209 d | 371.4 | 3.81 | 5.122 | 32 | residue |

![Periodogram, TESS](figures/residual_tess.svg)

