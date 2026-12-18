# CoRoT-1

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 36352297 | 3 | 2 min | 45,417 | 2458468 to 2460689 |

## CoRoT-1 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 41 | 41 | 2.12 | 0.14126 +0.00131 −0.00130 | 83.65 +0.78 −0.75 | 0.521 +0.045 −0.051 | 4.71 +0.14 −0.14 | 2.521 +0.025 −0.026 | 19954 +371 −365 | ok, 41 windows |

**All missions on one line:** 41 times over 6.1 yr; T0 2459378.975782 ± 0.000229, P 1.50896825 ± 4.0e-7 d; χ²ᵣ 0.7773, scatter 1.865 min (median error 2.12 min). No flag.

No period stands out in the O − C.

Period change (not significant): 6.196 ± 41.7 ms/yr (ΔBIC 3.692).

![O − C of CoRoT-1 b](figures/CoRoT-1_b_oc.svg)

**Transits and velocities in one fit** (48 velocities: SOPHIE · Barge 2008, 9; HARPS03 · DRS 3.3.6, 39; left out as too coarse for this planet: Gaia RVS): K 197.10 +3.70 −4.00 m/s, mass 1.1230 +0.0900 −0.0880 M Jup (356.9 M⊕), e 0.024 +0.013 −0.012 (consistent with zero: under 0.0473 at 95%). The catalogue: K 188 m/s, 1.03 M Jup, e 0.

**Long baseline:** 43 times over 15.13 yr (literature 2, TESS 41): dP/dt -10.79 ± 6.35 ms/yr (ΔBIC 0.8699). No flag; Q′★ above 2.7e+4 (95%) if the planet raises the tide.

![All published times of CoRoT-1 b](figures/CoRoT-1_b_baseline.svg)

![CoRoT-1 b folded, TESS](figures/CoRoT-1_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** CoRoT-1 b subtracted; 45,260 points over 2220.61 d, white noise 7794 ppm; periods 0.5 to 43.471 d; the periodogram's noise floor is SNR 5.82. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 39.86368 d | 11730 | 1.11 | 9.632 | 2 | alias (single event: one transit carries 60% of the SNR²) |
| 35.94266 d | 11730 | 1.11 | 9.632 | 2 | alias (single event: one transit carries 60% of the SNR²) |
| 32.72391 d | 11730 | 1.11 | 9.632 | 2 | alias (single event: one transit carries 60% of the SNR²) |
| 42.1635 d | 11740 | 1.11 | 9.631 | 2 | candidate (single event: one transit carries 60% of the SNR²) |
| 37.80176 d | 11740 | 1.11 | 9.631 | 2 | alias (single event: one transit carries 60% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

