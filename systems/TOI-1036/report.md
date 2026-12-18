# TOI-1036

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 146172354 | 5 | 30 min, 2 min | 69,303 | 2458544 to 2461099 |

## TOI-1036 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 33 | 31 | 2.2 | 0.04945 +0.00052 −0.00045 | 88.54 +1.04 −1.03 | 0.228 +0.142 −0.160 | 8.93 +0.21 −0.40 | 3.322 +0.022 −0.020 | 2445 +52 −45 | ok, 31 windows |

**All missions on one line:** 31 times over 7.0 yr; T0 2460192.133544 ± 0.000276, P 3.77952294 ± 1.4e-6 d; χ²ᵣ 0.7882, scatter 2.249 min (median error 2.2 min). No flag.

No period stands out in the O − C.

Period change (not significant): 38.4 ± 115 ms/yr (ΔBIC 3.322).

![O − C of TOI-1036 b](figures/TOI-1036_b_oc.svg)

**Transits and velocities in one fit** (23 velocities: HARPS post-2015, 23; left out as too coarse for this planet: Gaia RVS): K 11.41 +1.05 −1.00 m/s, mass 0.0891 +0.0112 −0.0106 M Jup (28.3 M⊕), e 0.038 +0.039 −0.026 (consistent with zero: under 0.111 at 95%).

![TOI-1036 b folded, TESS](figures/TOI-1036_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1036 b subtracted; 68,997 points over 2554.43 d, white noise 1276 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 6.5. Listed: 8.605717 d (345.1 ppm, SNR 8.902, 14 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 55.1766 d | 528.9 | 6.31 | 10.27 | 4 | alias |
| 27.5883 d | 528.9 | 6.31 | 10.27 | 4 | alias |
| 8.605717 d | 345.1 | 3.41 | 8.902 | 14 | candidate |
| 68.97035 d | 627.8 | 6.27 | 8.867 | 2 | alias (single event: one transit carries 52% of the SNR²) |
| 59.65003 d | 627.8 | 6.27 | 8.865 | 2 | alias (single event: one transit carries 52% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

