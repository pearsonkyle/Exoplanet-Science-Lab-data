# Kepler-1097

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr007008211 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1097 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 6 | 6 | 11.8 | 0.04045 +0.00131 −0.00123 | 89.73 +0.03 −0.03 | 0.771 +0.037 −0.046 | 164.79 +11.84 −11.24 | 6.091 +0.189 −0.171 | 1637 +108 −98 | ok, 6 windows |

**All missions on one line:** 6 times over 3.1 yr; T0 2455741.336288 ± 0.003210, P 187.74696994 ± 1.5e-3 d; χ²ᵣ 0.9915, scatter 13.29 min (median error 11.8 min). No flag.

![O − C of Kepler-1097 b](figures/Kepler-1097_b_oc.svg)

![Kepler-1097 b folded, Kepler](figures/Kepler-1097_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1097 b subtracted; 64,583 points over 1459.45 d, white noise 521.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.240275 d | 145.2 | 0.299 | 6.351 | 0 |  (0 transits with data) |
| 4.577855 d | 204.4 | 0.499 | 6.141 | 0 |  (0 transits with data) |
| 50.51251 d | 359.1 | 1.68 | 6.024 | 27 | candidate |
| 9.507158 d | 264.5 | 0.617 | 5.872 | 0 |  (0 transits with data) |
| 14.26111 d | 250.1 | 0.929 | 5.649 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

