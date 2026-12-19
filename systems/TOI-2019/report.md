# TOI-2019

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159781361 | 6 | 30 min, 2 min | 66,920 | 2458739 to 2460452 |

## TOI-2019 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | 4 | 7.02 | 0.03060 +0.00072 −0.00065 | 88.75 +0.57 −0.41 | 0.349 +0.094 −0.154 | 15.92 +0.65 −0.59 | 7.140 +0.114 −0.109 | 936 +44 −39 | ok, 4 windows |

**All missions on one line:** 4 times over 0.6 yr; T0 2458896.900599 ± 0.002050, P 15.34695672 ± 3.2e-4 d; χ²ᵣ 0.4118, scatter 3.883 min (median error 7.02 min). No flag.

![O − C of TOI-2019 b](figures/TOI-2019_b_oc.svg)

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the sets are too coarse for this planet: K < 178.3 m/s, mass < 2.493 M Jup (95%), e held. The catalogue: K 7.97 m/s, 0.1082345 M Jup, e 0.

![TOI-2019 b folded, TESS](figures/TOI-2019_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-2019 b subtracted; 66,596 points over 1713.61 d, white noise 863.6 ppm; periods 0.5 to 81.878 d; the periodogram's noise floor is SNR 5.59. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 78.90992 d | 501 | 3.75 | 5.715 | 2 | untested (single event: one transit carries 76% of the SNR²) |
| 71.39469 d | 500.9 | 3.75 | 5.713 | 2 | alias (single event: one transit carries 76% of the SNR²) |
| 55.5292 d | 500.8 | 3.75 | 5.711 | 2 | candidate (single event: one transit carries 76% of the SNR²) |
| 33.31752 d | 500.8 | 3.75 | 5.711 | 2 | candidate (single event: one transit carries 76% of the SNR²) |
| 51.6996 d | 500.7 | 3.75 | 5.71 | 2 | candidate (single event: one transit carries 76% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

