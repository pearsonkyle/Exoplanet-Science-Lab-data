# NGTS-17

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 1309019 | 4 | 2 min | 68,925 | 2460989 to 2461318 |

## NGTS-17 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 30 | 24 | 7.94 | 0.09086 +0.00181 −0.00201 | 86.71 +1.13 −0.82 | 0.425 +0.083 −0.134 | 7.42 +0.37 −0.33 | 3.374 +0.060 −0.058 | 8255 +332 −361 | ok, 24 windows |

**All missions on one line:** 24 times over 0.9 yr; T0 2461172.721427 ± 0.001110, P 3.24246910 ± 2.8e-5 d; χ²ᵣ 1.056, scatter 9.494 min (median error 7.94 min). No flag.

No period stands out in the O − C.

Period change (not significant): 9780 ± 43000 ms/yr (ΔBIC 3.123).

![O − C of NGTS-17 b](figures/NGTS-17_b_oc.svg)

**Transits and velocities in one fit** (7 velocities: Gaia RVS, 7): the sets are too coarse for this planet: K < 27710 m/s, mass < 230.4 M Jup (95%), e held. The catalogue: K 93 m/s, 0.764 M Jup, e 0.

![NGTS-17 b folded, TESS](figures/NGTS-17_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** NGTS-17 b subtracted; 67,980 points over 329.732 d, white noise 10180 ppm; periods 0.5 to 64.843 d; the periodogram's noise floor is SNR 4.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.33795 d | 6626 | 1.06 | 5.786 | 4 | candidate |
| 3.052075 d | 2181 | 0.952 | 5.563 | 32 | residue |
| 51.86852 d | 7485 | 1.23 | 5.505 | 2 | alias (single event: one transit carries 73% of the SNR²) |
| 10.80037 d | 2581 | 1.71 | 5.346 | 12 | candidate |
| 0.7562275 d | 1481 | 0.427 | 5.154 | 128 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

