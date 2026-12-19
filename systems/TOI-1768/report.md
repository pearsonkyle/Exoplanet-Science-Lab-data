# TOI-1768

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137906197 | 4 | 2 min | 56,108 | 2458870 to 2460367 |

## TOI-1768.01

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | 11 | 8.91 | 0.02611 +0.00064 −0.00068 | 89.43 +0.41 −0.55 | 0.129 +0.120 −0.092 | 13.02 +0.36 −0.40 | 4.359 +0.117 −0.094 | 682 +34 −35 | ok, 11 windows |

**All missions on one line:** 11 times over 4.1 yr; T0 2459553.646653 ± 0.001920, P 7.33769409 ± 2.2e-5 d; χ²ᵣ 1.468, scatter 9.835 min (median error 8.91 min). No flag.

No period stands out in the O − C.

Period change (not significant): -7902 ± 4010 ms/yr (ΔBIC -3.306).

![O − C of TOI-1768.01](figures/TOI-1768.01_oc.svg)

**Transits and velocities in one fit** (23 velocities: Gaia RVS, 23): the sets are too coarse for this planet: K < 847.1 m/s, mass < 7.68 M Jup (95%), e held.

![TOI-1768.01 folded, TESS](figures/TOI-1768.01_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1768.01 subtracted; 55,829 points over 1497.01 d, white noise 998.4 ppm; periods 0.5 to 51.353 d; the periodogram's noise floor is SNR 5.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.023598 d | 259.8 | 0.512 | 5.506 | 37 | candidate |
| 1.642737 d | 184.9 | 0.676 | 5.139 | 48 | candidate |
| 5.997952 d | 213.6 | 1.76 | 5.012 | 13 | candidate |
| 0.5006606 d | 105.6 | 0.596 | 4.957 | 155 | candidate |
| 3.913827 d | 236.8 | 0.785 | 4.822 | 22 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

