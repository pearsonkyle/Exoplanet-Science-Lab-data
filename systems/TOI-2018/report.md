# TOI-2018

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 357501308 | 4 | 2 min | 39,514 | 2458956 to 2460452 |

## TOI-2018 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | 8 | 2.48 | 0.03509 +0.00059 −0.00064 | 88.67 +0.24 −0.22 | 0.501 +0.060 −0.072 | 21.65 +0.86 −0.85 | 2.377 +0.035 −0.031 | 1231 +42 −45 | ok, 8 windows |

**All missions on one line:** 8 times over 4.1 yr; T0 2459776.173032 ± 0.000523, P 7.43559467 ± 6.4e-6 d; χ²ᵣ 0.6848, scatter 1.462 min (median error 2.48 min). No flag.

Period change (not significant): 1876 ± 1030 ms/yr (ΔBIC -1.237).

![O − C of TOI-2018 b](figures/TOI-2018_b_oc.svg)

**Transits and velocities in one fit** (3 velocities: HIRES post-2004, 3; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 5.67 m/s, mass < 0.03738 M Jup (95%), e held. The catalogue: K 4.4 m/s, 0.02894644 M Jup, e 0.

![TOI-2018 b folded, TESS](figures/TOI-2018_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-2018 b subtracted; 39,271 points over 1496.48 d, white noise 639.1 ppm; periods 0.5 to 38.047 d; the periodogram's noise floor is SNR 5.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.74954 d | 491.5 | 5.14 | 8.456 | 2 | alias (single event: one transit carries 57% of the SNR²) |
| 35.9081 d | 491.4 | 5.14 | 8.453 | 2 | alias (single event: one transit carries 57% of the SNR²) |
| 34.23796 d | 491.3 | 5.14 | 8.451 | 2 | alias (single event: one transit carries 57% of the SNR²) |
| 32.71627 d | 491.3 | 5.14 | 8.449 | 2 | alias (single event: one transit carries 57% of the SNR²) |
| 9.655357 d | 220.2 | 4.19 | 6.762 | 6 | candidate (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 1, 3.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

