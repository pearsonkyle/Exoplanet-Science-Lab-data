# Kepler-720

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 268159158 | 7 | 2 min | 129,011 | 2459420 to 2460559 |
| Kepler | kplr008255887 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-720 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 39 | folded (SNR 13.5) | — | 0.09325 +0.00400 −0.00420 | 86.74 +0.68 −0.66 | 0.572 +0.083 −0.095 | 10.05 +0.59 −0.57 | 3.352 +0.109 −0.116 | 8696 +762 −766 | ok, 38 windows |
| Kepler | 286 | 285 | 1.56 | 0.08376 +0.00080 −0.00074 | 87.15 +0.31 −0.33 | 0.525 +0.043 −0.044 | 10.55 +0.29 −0.31 | 3.239 +0.019 −0.016 | 7015 +135 −124 | ok, not converged, 285 windows |

TESS: too shallow to time transit by transit; all 43 transits folded at one period: T0 2459990.55986 ± 0.00255, P 4.7083517 ± 0.0000365 d, 8010 ppm in the fold.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 285 times over 4.0 yr; T0 2455691.862146 ± 0.000071, P 4.70832647 ± 8.0e-7 d; χ²ᵣ 1.196, scatter 1.923 min (median error 1.56 min). No flag.

No period stands out in the O − C.

Period change (not significant): 85.73 ± 134 ms/yr (ΔBIC 5.166).

![O − C of Kepler-720 b](figures/Kepler-720_b_oc.svg)

**Velocities:** no velocities.

![Kepler-720 b folded, TESS](figures/Kepler-720_b_tess_fold.svg)

![Kepler-720 b folded, Kepler](figures/Kepler-720_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-720 b subtracted; 128,514 points over 1139.21 d, white noise 31050 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 5.84. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.05912 d | 15280 | 4.91 | 6.718 | 2 | candidate (single event: one transit carries 61% of the SNR²) |
| 66.4647 d | 13310 | 2.51 | 6.331 | 3 | candidate |
| 89.93666 d | 14850 | 4.5 | 6.247 | 2 | candidate (single event: one transit carries 53% of the SNR²) |
| 10.91698 d | 4693 | 3.11 | 5.376 | 17 | candidate |
| 6.625626 d | 3934 | 2.51 | 5.285 | 28 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-720 b subtracted; 64,642 points over 1459.45 d, white noise 417.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5335966 d | 76.52 | 0.228 | 5.531 | 0 |  (0 transits with data) |
| 4.062425 d | 90.23 | 1.07 | 5.129 | 62 | unstable |
| 0.5661982 d | 58.94 | 0.333 | 5.02 | 0 |  (0 transits with data) |
| 3.328526 d | 94.09 | 0.75 | 4.962 | 0 |  (0 transits with data) |
| 1.100107 d | 63.86 | 0.515 | 4.854 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

