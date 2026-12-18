# CoRoT-5

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 234112540 | 3 | 2 min | 46,467 | 2458468 to 2460689 |

## CoRoT-5 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | 16 | 6.23 | 0.12277 +0.00332 −0.00306 | 85.13 +0.31 −0.30 | 0.816 +0.021 −0.027 | 9.01 +0.36 −0.35 | 2.847 +0.078 −0.069 | 15072 +825 −742 | ok, 16 windows |

**All missions on one line:** 16 times over 6.1 yr; T0 2459544.505847 ± 0.001100, P 4.03792386 ± 5.1e-6 d; χ²ᵣ 0.941, scatter 6.088 min (median error 6.23 min). No flag.

No period stands out in the O − C.

Period change (not significant): 407.6 ± 555 ms/yr (ΔBIC 2.233).

![O − C of CoRoT-5 b](figures/CoRoT-5_b_oc.svg)

**Transits and velocities in one fit** (5 velocities: SOPHIE · Rauer 2009, 5; left out as too coarse for this planet: HARPS03 · DRS 3.3.6, Gaia RVS): K 80.87 +15.68 −17.61 m/s, mass 0.6324 +0.1237 −0.1375 M Jup (201.0 M⊕), e held. The catalogue: K 59.1 m/s, 0.467 M Jup, e 0.09.

**Long baseline:** 50 times over 17.21 yr (literature 34, TESS 16): dP/dt 49.44 ± 27.3 ms/yr (ΔBIC 0.6214). No flag; Q′★ above 4.3e+23 (95%) if the planet raises the tide.

![All published times of CoRoT-5 b](figures/CoRoT-5_b_baseline.svg)

![CoRoT-5 b folded, TESS](figures/CoRoT-5_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** CoRoT-5 b subtracted; 46,288 points over 2220.61 d, white noise 10500 ppm; periods 0.5 to 43.471 d; the periodogram's noise floor is SNR 5.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 39.99955 d | 8180 | 2.43 | 6.933 | 2 | alias (single event: one transit carries 52% of the SNR²) |
| 42.30722 d | 8170 | 2.43 | 6.932 | 2 | untested (single event: one transit carries 52% of the SNR²) |
| 37.93061 d | 8170 | 2.43 | 6.932 | 2 | alias (single event: one transit carries 52% of the SNR²) |
| 24.17555 d | 5131 | 2.48 | 6.836 | 4 | candidate |
| 20.18954 d | 5981 | 1.27 | 5.956 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

