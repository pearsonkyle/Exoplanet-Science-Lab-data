# TOI-1291

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 198186769 | 43 | 30 min, 2 min | 456,899 | 2458683 to 2460663 |

## TOI-1291 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 141 | 113 | 17 | 0.02986 +0.00035 −0.00030 | 89.10 +0.64 −1.06 | 0.108 +0.123 −0.076 | 6.89 +0.07 −0.14 | 8.158 +0.054 −0.054 | 891 +21 −18 | ok, not converged, 57 windows |

TESS fit: 57 of 113 windows fitted (one in 2), to keep the fit under 60000 points.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 113 times over 5.4 yr; T0 2459913.480218 ± 0.000938, P 7.16203103 ± 1.2e-5 d; χ²ᵣ 0.9072, scatter 17.9 min (median error 17 min). No flag.

No period stands out in the O − C.

Period change (not significant): 1749 ± 1300 ms/yr (ΔBIC 2.924).

![O − C of TOI-1291 b](figures/TOI-1291_b_oc.svg)

**Transits and velocities in one fit** (40 velocities: Gaia RVS, 40): the sets are too coarse for this planet: K < 895.3 m/s, mass < 6.003 M Jup (95%), e held.

![TOI-1291 b folded, TESS](figures/TOI-1291_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1291 b subtracted; 454,305 points over 1979.4 d, white noise 1537 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.66. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.80214 d | 169.8 | 4.59 | 6.415 | 39 | alias |
| 8.42328 d | 70.18 | 8.4 | 6.306 | 110 | alias (one transit deviates (epoch 145, 4.6σ; another planet's transit or a gap's edge?)) |
| 10.91928 d | 71.49 | 9.04 | 5.835 | 85 | alias |
| 68.38339 d | 187.1 | 9.96 | 5.556 | 11 | alias (one transit deviates (epoch 15, 3.6σ; another planet's transit or a gap's edge?)) |
| 28.81841 d | 160.5 | 5.84 | 5.484 | 26 | alias (one transit deviates (epoch 43, 3.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

