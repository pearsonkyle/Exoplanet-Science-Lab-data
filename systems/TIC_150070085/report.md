# TIC 150070085

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 150070085 | 2 | 30 min, 2 min | 17,536 | 2458843 to 2459607 |

## TIC 150070085 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | 3 | 19.1 | 0.30789 +0.17696 −0.17028 | 84.80 +2.52 −2.48 | 1.812 +0.879 −0.897 | 19.89 +0.84 −0.60 | 0.000 +3.905 −0.000 | 94798 +140280 −75860 | ok, 3 windows |

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**All missions on one line:** 3 times over 2.0 yr; T0 2459294.233722 ± 0.107000, P 10.47330710 ± 3.1e-3 d; χ²ᵣ 252.2, scatter 218.4 min (median error 19.1 min). No flag.

![O − C of TIC 150070085 b](figures/TIC_150070085_b_oc.svg)

**Transits and velocities in one fit** (42 velocities: Gaia RVS, 42): the sets are too coarse for this planet: K < 1629 m/s, mass < 19.18 M Jup (95%), e held.

![TIC 150070085 b folded, TESS](figures/TIC_150070085_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 150070085 b subtracted; 17,466 points over 764.116 d, white noise 848.4 ppm; periods 0.5 to 36.8 d; the periodogram's noise floor is SNR 3.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.844039 d | 1070 | 11.5 | 7.237 | 18 | candidate |
| 2.894134 d | 1195 | 6.09 | 6.222 | 16 | candidate |
| 2.811163 d | 1055 | 8.05 | 5.977 | 17 | candidate |
| 1.427503 d | 816.2 | 4.82 | 5.914 | 35 | alias (odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (1286 and 405 ppm): an eclipsing binary at 2.8550 d?) |
| 5.644345 d | 1274 | 7.6 | 5.118 | 9 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

