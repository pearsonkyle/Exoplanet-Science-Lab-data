# TOI-2005

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 147660886 | 6 | 30 min, 2 min | 66,080 | 2458544 to 2461099 |

## TOI-2005 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | 5 | 1.36 | 0.05407 +0.00086 −0.00076 | 86.75 +0.08 −0.10 | 0.894 +0.006 −0.005 | 15.74 +0.33 −0.39 | 4.700 +0.067 −0.060 | 2923 +93 −81 | ok, 5 windows |

**All missions on one line:** 5 times over 6.9 yr; T0 2460349.654445 ± 0.000534, P 17.30595733 ± 1.2e-5 d; χ²ᵣ 1.423, scatter 1.42 min (median error 1.36 min). No flag.

![O − C of TOI-2005 b](figures/TOI-2005_b_oc.svg)

**Transits and velocities in one fit** (62 velocities: Gaia RVS, 62): the amplitude is not measured: K < 5371 m/s, mass < 49.44 M Jup (95%), e 0.750 +0.077 −0.079, ω 32.9 +47.5 −20.1°. The catalogue: K 1320 m/s, 6.4 M Jup, e 0.597.

![TOI-2005 b folded, TESS](figures/TOI-2005_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-2005 b subtracted; 65,778 points over 2554.61 d, white noise 765.2 ppm; periods 0.5 to 87.521 d; the periodogram's noise floor is SNR 5.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.004078 d | 104.4 | 5.62 | 9.873 | 135 | threshold |
| 2.008161 d | 110.5 | 5.58 | 7.462 | 69 | alias |
| 3.012257 d | 121.8 | 5.85 | 6.776 | 46 | alias |
| 4.016359 d | 125.3 | 5.91 | 6.144 | 35 | alias |
| 5.020825 d | 140.1 | 5.4 | 5.828 | 27 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

