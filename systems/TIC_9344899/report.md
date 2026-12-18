# TIC 9344899

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 9344899 | 4 | 30 min, 10 min, 2 min | 46,525 | 2458438 to 2461345 |

## TIC 9344899 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | 11 | 3.99 | 0.09203 +0.00149 −0.00153 | 89.29 +0.46 −0.55 | 0.200 +0.141 −0.128 | 16.61 +0.39 −0.65 | 4.112 +0.059 −0.052 | 8470 +276 −280 | ok, 11 windows |

**All missions on one line:** 11 times over 7.9 yr; T0 2460562.540627 ± 0.001510, P 8.58215594 ± 1.5e-5 d; χ²ᵣ 2.976, scatter 8.14 min (median error 3.99 min). No flag.

No period stands out in the O − C.

Period change (not significant): 466.5 ± 2290 ms/yr (ΔBIC 2.275).

![O − C of TIC 9344899 b](figures/TIC_9344899_b_oc.svg)

**Transits and velocities in one fit** (39 velocities: Gaia RVS, 39): the amplitude is not measured: K < 5045 m/s, mass < 50.22 M Jup (95%), e 0.172 +0.203 −0.121 (consistent with zero: under 0.498 at 95%). The catalogue: K 1915 m/s, 19.4 M Jup, e 0.029.

![TIC 9344899 b folded, TESS](figures/TIC_9344899_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 9344899 b subtracted; 46,189 points over 2907.25 d, white noise 5310 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 6.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 46.8692 d | 7254 | 4.75 | 10.38 | 2 | alias (single event: one transit carries 55% of the SNR²) |
| 53.70429 d | 7256 | 4.75 | 10.38 | 2 | alias (single event: one transit carries 55% of the SNR²) |
| 62.87332 d | 7259 | 4.75 | 10.38 | 2 | alias (single event: one transit carries 55% of the SNR²) |
| 39.65856 d | 7270 | 4.75 | 10.38 | 2 | alias (single event: one transit carries 55% of the SNR²) |
| 54.84694 d | 7271 | 4.75 | 10.38 | 2 | alias (single event: one transit carries 55% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

