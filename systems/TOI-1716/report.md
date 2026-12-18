# TOI-1716

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 14336130 | 4 | 2 min | 58,792 | 2458843 to 2460313 |

## TOI-1716.01

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | 11 | 8.47 | 0.02195 +0.00057 −0.00058 | 87.55 +0.39 −0.37 | 0.614 +0.057 −0.071 | 14.41 +0.77 −0.75 | 3.507 +0.079 −0.079 | 482 +25 −25 | ok, 11 windows |

**All missions on one line:** 11 times over 4.0 yr; T0 2459813.738593 ± 0.002420, P 8.08237060 ± 3.6e-5 d; χ²ᵣ 2.616, scatter 11.9 min (median error 8.47 min). No flag.

No period stands out in the O − C.

Period change (not significant): -3130 ± 5590 ms/yr (ΔBIC 1.578).

![O − C of TOI-1716.01](figures/TOI-1716.01_oc.svg)

**Transits and velocities in one fit** (23 velocities: Gaia RVS, 23): the sets are too coarse for this planet: K < 351.3 m/s, mass < 3.775 M Jup (95%), e held.

![TOI-1716.01 folded, TESS](figures/TOI-1716.01_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1716.01 subtracted; 58,511 points over 1470.1 d, white noise 566.2 ppm; periods 0.5 to 54.892 d; the periodogram's noise floor is SNR 5.74. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.3471 d | 107.9 | 1.47 | 6.085 | 34 | candidate |
| 49.16063 d | 398.1 | 1.99 | 6.065 | 2 | candidate (single event: one transit carries 50% of the SNR²) |
| 11.04701 d | 119.9 | 5.33 | 5.761 | 7 | candidate |
| 47.24151 d | 397.8 | 1.69 | 5.679 | 2 | candidate (single event: one transit carries 51% of the SNR²) |
| 4.010913 d | 165.9 | 0.875 | 5.656 | 20 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

