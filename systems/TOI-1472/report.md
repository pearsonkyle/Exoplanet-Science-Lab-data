# TOI-1472

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 306955329 | 5 | 2 min | 75,288 | 2458765 to 2460636 |

## TOI-1472 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | 19 | 4.25 | 0.04534 +0.00077 −0.00085 | 88.34 +0.38 −0.30 | 0.468 +0.064 −0.093 | 16.72 +0.69 −0.65 | 2.636 +0.039 −0.036 | 2056 +70 −77 | ok, 19 windows |

**All missions on one line:** 19 times over 5.1 yr; T0 2460076.466201 ± 0.000731, P 6.36339073 ± 8.3e-6 d; χ²ᵣ 1.424, scatter 5.491 min (median error 4.25 min). No flag.

No period stands out in the O − C.

Period change (not significant): 287 ± 769 ms/yr (ΔBIC 2.746).

![O − C of TOI-1472 b](figures/TOI-1472_b_oc.svg)

**All 2 planets of the star in one fit** (TESS; one stellar density, 2.208 +0.327 −0.235 g/cm³, every a/R★ from it): Rp/R★ 0.04555 +0.00085 −0.00094, i 88.28 +0.34 −0.27°, b 0.508 +0.057 −0.087, a/R★ 16.78 +0.79 −0.62.

**Transits and velocities in one fit** (40 velocities: Gaia RVS, 40): the sets are too coarse for this planet: K < 524.3 m/s, mass < 4.387 M Jup (95%), e held. The catalogue: K 6.841 m/s, 0.057 M Jup, e 0.041.

![TOI-1472 b folded, TESS](figures/TOI-1472_b_tess_fold.svg)

## TOI-1472 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | 6 | 10.4 | 0.03615 +0.00172 −0.00156 | 88.68 +0.19 −0.17 | 0.647 +0.066 −0.074 | 30.38 +1.29 −1.12 | 2.971 +0.184 −0.181 | 1306 +127 −110 | ok, 6 windows |

**All missions on one line:** 6 times over 2.0 yr; T0 2460202.690681 ± 0.003610, P 15.53788497 ± 1.6e-4 d; χ²ᵣ 2.593, scatter 12.31 min (median error 10.4 min). No flag.

![O − C of TOI-1472 c](figures/TOI-1472_c_oc.svg)

**All 2 planets of the star in one fit** (TESS; one stellar density, 2.208 +0.327 −0.235 g/cm³, every a/R★ from it): Rp/R★ 0.03667 +0.00153 −0.00151, i 88.68 +0.15 −0.14°, b 0.702 +0.059 −0.063, a/R★ 30.43 +1.44 −1.12.

**Transits and velocities in one fit** (40 velocities: Gaia RVS, 40): the sets are too coarse for this planet: K < 272.2 m/s, mass < 3.047 M Jup (95%), e held. The catalogue: K 6.03 m/s, 0.067 M Jup, e 0.172.

![TOI-1472 c folded, TESS](figures/TOI-1472_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1472 b, TOI-1472 c subtracted; 74,889 points over 1871.32 d, white noise 1397 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 4.52. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5697211 d | 446.1 | 2.24 | 16.06 | 183 | threshold (secondary eclipse at phase 0.683, 93% of the transit's depth (SNR 15.2): a companion that bright is a star (eclipsing binary)) |
| 0.7600243 d | 423.7 | 2.45 | 14.85 | 141 | threshold (secondary eclipse at phase 0.246, 96% of the transit's depth (SNR 14.1): a companion that bright is a star (eclipsing binary)) |
| 0.9500274 d | 457.5 | 2.24 | 12.98 | 113 | threshold (secondary eclipse at phase 0.606, 102% of the transit's depth (SNR 13.0): a companion that bright is a star (eclipsing binary)) |
| 1.140034 d | 429.9 | 2.38 | 11.95 | 96 | threshold (secondary eclipse at phase 0.333, 97% of the transit's depth (SNR 11.5): a companion that bright is a star (eclipsing binary)) |
| 1.329346 d | 484.9 | 2.24 | 11.57 | 82 | threshold (secondary eclipse at phase 0.433, 97% of the transit's depth (SNR 11.0): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

