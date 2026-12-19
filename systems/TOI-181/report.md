# TOI-181

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 76923707 | 5 | 2 min | 75,373 | 2458354 to 2461260 |

## TOI-181 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | 22 | 0.844 | 0.08371 +0.00064 −0.00067 | 88.18 +0.14 −0.15 | 0.562 +0.032 −0.032 | 15.37 +0.35 −0.40 | 2.439 +0.014 −0.014 | 7008 +107 −112 | ok, 22 windows |

**All missions on one line:** 22 times over 7.9 yr; T0 2459939.804745 ± 0.000165, P 4.53205350 ± 6.7e-7 d; χ²ᵣ 1.65, scatter 1.465 min (median error 0.844 min). No flag.

No period stands out in the O − C.

Period change (not significant): -130.7 ± 60.2 ms/yr (ΔBIC -4.686).

![O − C of TOI-181 b](figures/TOI-181_b_oc.svg)

**Transits and velocities in one fit** (23 velocities: HARPS post-2015, 23; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 140.1 m/s, mass < 0.815 M Jup (95%), e 0.135 +0.563 −0.102 (consistent with zero: under 0.83 at 95%). The catalogue: K 20.561 m/s, 0.1452 M Jup, e 0.1543.

![TOI-181 b folded, TESS](figures/TOI-181_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-181 b subtracted; 74,885 points over 2906.2 d, white noise 1285 ppm; periods 0.5 to 64.843 d; the periodogram's noise floor is SNR 6.54. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 31.94022 d | 1164 | 2.37 | 8.986 | 3 | candidate (single event: one transit carries 61% of the SNR²) |
| 62.10636 d | 1375 | 2.37 | 8.839 | 2 | alias (single event: one transit carries 67% of the SNR²) |
| 53.23403 d | 1375 | 2.37 | 8.839 | 2 | candidate (single event: one transit carries 67% of the SNR²) |
| 46.57977 d | 1375 | 2.37 | 8.839 | 2 | candidate (single event: one transit carries 67% of the SNR²) |
| 64.31961 d | 1209 | 3.92 | 8.784 | 2 | candidate (single event: one transit carries 63% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

