# TOI-1173

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 232967440 | 9 | 2 min | 147,391 | 2458683 to 2460367 |

## TOI-1173 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 28 | 28 | 0.96 | 0.08859 +0.00054 −0.00065 | 87.26 +0.10 −0.10 | 0.743 +0.013 −0.014 | 16.11 +0.29 −0.29 | 2.571 +0.015 −0.015 | 7848 +96 −115 | ok, 28 windows |

**All missions on one line:** 28 times over 4.6 yr; T0 2459338.639818 ± 0.000129, P 7.06439787 ± 1.6e-6 d; χ²ᵣ 0.7047, scatter 0.9294 min (median error 0.96 min). No flag.

No period stands out in the O − C.

Period change (not significant): 14.37 ± 200 ms/yr (ΔBIC 3.327).

![O − C of TOI-1173 b](figures/TOI-1173_b_oc.svg)

**Transits and velocities in one fit** (35 velocities: Gaia RVS, 35): the sets are too coarse for this planet: K < 782.3 m/s, mass < 6.939 M Jup (95%), e held. The catalogue: K 10.05 m/s, 0.089 M Jup, e 0.037.

![TOI-1173 b folded, TESS](figures/TOI-1173_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1173 b subtracted; 146,804 points over 1684.09 d, white noise 1187 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.53. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 44.23937 d | 793.3 | 1.45 | 6.149 | 3 | candidate |
| 63.03756 d | 523.2 | 2.84 | 5.819 | 3 | candidate (single event: one transit carries 54% of the SNR²) |
| 6.608677 d | 233.8 | 1.29 | 5.738 | 33 | unstable |
| 75.06062 d | 406.7 | 4.3 | 5.652 | 3 | candidate (single event: one transit carries 52% of the SNR²) |
| 4.336863 d | 253.7 | 0.713 | 5.427 | 45 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

