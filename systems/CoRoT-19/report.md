# CoRoT-19

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 42821097 | 3 | 2 min | 46,296 | 2458468 to 2460689 |

## CoRoT-19 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | 17 | 7.3 | 0.07907 +0.00147 −0.00159 | 87.55 +1.48 −1.16 | 0.279 +0.118 −0.166 | 6.52 +0.21 −0.24 | 4.777 +0.070 −0.068 | 6252 +235 −248 | ok, 17 windows |

**All missions on one line:** 17 times over 6.1 yr; T0 2459333.845724 ± 0.002000, P 3.89713678 ± 9.0e-6 d; χ²ᵣ 2.771, scatter 12.33 min (median error 7.3 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 1004 ± 951 ms/yr (ΔBIC -0.2583).

![O − C of CoRoT-19 b](figures/CoRoT-19_b_oc.svg)

**Transits and velocities in one fit** (21 velocities: SOPHIE · Guenther 2012, 6; HARPS03 · DRS 3.3.6, 10; FIES · Guenther 2012, 5; left out as too coarse for this planet: SANDIFORD CASSEGRAIN · Guenther 2012, Sandiford · Guenther 2012, Gaia RVS): K 132.10 +22.70 −21.60 m/s, mass 1.1560 +0.1950 −0.1948 M Jup (367.4 M⊕), e 0.072 +0.094 −0.052 (consistent with zero: under 0.256 at 95%). The catalogue: K 126 m/s, 1.11 M Jup, e 0.047.

![CoRoT-19 b folded, TESS](figures/CoRoT-19_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** CoRoT-19 b subtracted; 46,114 points over 2220.61 d, white noise 7786 ppm; periods 0.5 to 43.471 d; the periodogram's noise floor is SNR 4.99. Listed: 0.8976569 d (1613 ppm, SNR 9.067, 73 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8976569 d | 1613 | 1.64 | 9.067 | 73 | threshold |
| 0.6722152 d | 1300 | 1.49 | 8.154 | 98 | threshold (one transit deviates (epoch 3303, -8.1σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.324, 89% of the transit's depth (SNR 7.2): a companion that bright is a star (eclipsing binary)) |
| 1.793121 d | 2048 | 1.34 | 7.575 | 36 | alias |
| 1.121039 d | 1477 | 1.61 | 7.349 | 58 | candidate |
| 2.016054 d | 1796 | 1.97 | 7.036 | 31 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

