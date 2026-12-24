# NGTS-18

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 142211778 | 4 | 2 min | 68,127 | 2460014 to 2461125 |

## NGTS-18 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 32 | folded (SNR 28.1) | — | 0.09369 +0.00214 −0.00218 | 87.93 +1.28 −1.25 | 0.250 +0.135 −0.153 | 6.91 +0.21 −0.28 | 3.599 +0.073 −0.064 | 8777 +406 −404 | ok, 32 windows |

TESS: too shallow to time transit by transit; all 36 transits folded at one period: T0 2460569.12654 ± 0.00282, P 3.0512564 ± 0.0000268 d, 8970 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (10 velocities: HARPS15 EGGS · DRS 3.3.6, 10; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 18370 m/s, mass < 143.9 M Jup (95%), e held. The catalogue: K 62 m/s, 0.409 M Jup, e 0.

![NGTS-18 b folded, TESS](figures/NGTS-18_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** NGTS-18 b subtracted; 67,813 points over 1110.67 d, white noise 12780 ppm; periods 0.5 to 62.718 d; the periodogram's noise floor is SNR 5.22. Listed: 54.95597 d (7898 ppm, SNR 10.42, 2 transits); 29.5605 d (9285 ppm, SNR 8.138, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 54.95597 d | 7898 | 6.58 | 10.42 | 2 | candidate (single event: one transit carries 55% of the SNR²) |
| 42.27382 d | 7898 | 6.58 | 10.42 | 2 | alias (single event: one transit carries 55% of the SNR²) |
| 47.7878 d | 7871 | 6.58 | 10.41 | 2 | alias (single event: one transit carries 55% of the SNR²) |
| 20.03124 d | 6547 | 4.51 | 9.463 | 6 | candidate |
| 29.5605 d | 9285 | 2.18 | 8.138 | 3 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)
