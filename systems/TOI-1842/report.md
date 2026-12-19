# TOI-1842

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 404505029 | 2 | 2 min | 24,090 | 2458930 to 2459692 |

## TOI-1842 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | 4 | 1.61 | 0.05522 +0.00053 −0.00047 | 84.50 +0.35 −0.32 | 0.724 +0.020 −0.024 | 10.27 +0.32 −0.29 | 4.207 +0.044 −0.041 | 3050 +58 −51 | ok, 4 windows |

**All missions on one line:** 4 times over 2.1 yr; T0 2459354.589797 ± 0.000555, P 9.57392895 ± 1.5e-5 d; χ²ᵣ 0.7631, scatter 0.9626 min (median error 1.61 min). No flag.

![O − C of TOI-1842 b](figures/TOI-1842_b_oc.svg)

**Transits and velocities in one fit** (22 velocities: Gaia RVS, 22): the sets are too coarse for this planet: K < 331.7 m/s, mass < 4.323 M Jup (95%), e held. The catalogue: K 21.7 m/s, 0.28128386 M Jup, e 0.276.

![TOI-1842 b folded, TESS](figures/TOI-1842_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1842 b subtracted; 23,954 points over 761.685 d, white noise 732.5 ppm; periods 0.5 to 26.371 d; the periodogram's noise floor is SNR 3.68. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.862017 d | 258.4 | 1.28 | 4.839 | 9 | alias |
| 2.7076 d | 253.1 | 0.954 | 4.733 | 12 | candidate |
| 4.806124 d | 248.2 | 1.49 | 4.516 | 8 | alias |
| 7.643816 d | 250.8 | 2.75 | 4.495 | 4 | candidate |
| 0.9155985 d | 210.1 | 0.378 | 4.429 | 38 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

