# TOI-1422

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 333473672 | 4 | 2 min | 59,361 | 2458739 to 2460610 |

## TOI-1422 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | 7 | 6.65 | 0.03476 +0.00066 −0.00068 | 89.80 +0.13 −0.21 | 0.056 +0.058 −0.038 | 20.05 +0.28 −0.30 | 4.175 +0.058 −0.059 | 1208 +46 −47 | ok, 7 windows |

**All missions on one line:** 7 times over 5.1 yr; T0 2459616.858389 ± 0.038700, P 12.99872989 ± 5.9e-4 d; χ²ᵣ 469.1, scatter 133.2 min (median error 6.65 min). Flags: excess scatter.

![O − C of TOI-1422 b](figures/TOI-1422_b_oc.svg)

**All 2 planets of the star in one fit** (TESS; one stellar density, 1.312 +0.115 −0.119 g/cm³, every a/R★ from it): Rp/R★ 0.03452 +0.00064 −0.00080, i 89.35 +0.35 −0.32°, b 0.258 +0.115 −0.137, a/R★ 22.72 +0.64 −0.71.

**Transits and velocities in one fit** (51 velocities: Gaia RVS, 51): the sets are too coarse for this planet: K < 217.9 m/s, mass < 2.34 M Jup (95%), e held. The catalogue: K 2.64 m/s, 0.02989034 M Jup, e 0.2.

![TOI-1422 b folded, TESS](figures/TOI-1422_b_tess_fold.svg)

## TOI-1422 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | 3 | 23.8 | 0.02457 +0.00106 −0.00108 | 89.83 +0.12 −0.17 | 0.099 +0.099 −0.068 | 41.55 +1.46 −1.36 | 5.271 +0.189 −0.202 | 604 +53 −52 | ok, 3 windows |

**All missions on one line:** 3 times over 5.0 yr; T0 2459758.685152 ± 0.013500, P 34.56270748 ± 6.7e-4 d; χ²ᵣ 2.302, scatter 18.93 min (median error 23.8 min). No flag.

![O − C of TOI-1422 c](figures/TOI-1422_c_oc.svg)

**All 2 planets of the star in one fit** (TESS; one stellar density, 1.312 +0.115 −0.119 g/cm³, every a/R★ from it): Rp/R★ 0.02431 +0.00107 −0.00098, i 89.80 +0.13 −0.18°, b 0.153 +0.132 −0.102, a/R★ 43.60 +1.23 −1.36.

**Transits and velocities in one fit** (51 velocities: Gaia RVS, 51): the sets are too coarse for this planet: K < 521.3 m/s, mass < 8.14 M Jup (95%), e held. The catalogue: K 2.8 m/s, 0.04404893 M Jup, e 0.2.

![TOI-1422 c folded, TESS](figures/TOI-1422_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1422 b, TOI-1422 c subtracted; 59,098 points over 1871.65 d, white noise 1079 ppm; periods 0.5 to 58.675 d; the periodogram's noise floor is SNR 5.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.982116 d | 272.6 | 2.25 | 6.074 | 12 | candidate |
| 3.471163 d | 197.3 | 2.03 | 5.876 | 24 | candidate |
| 5.799427 d | 545 | 0.408 | 5.75 | 15 | candidate |
| 9.155277 d | 404.6 | 1.05 | 5.703 | 11 | candidate (one transit deviates (epoch 5, 3.5σ; another planet's transit or a gap's edge?)) |
| 10.2555 d | 445.2 | 0.917 | 5.453 | 9 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

