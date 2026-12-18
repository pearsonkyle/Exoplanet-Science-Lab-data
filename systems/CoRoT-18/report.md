# CoRoT-18

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 37168957 | 3 | 2 min | 46,324 | 2458468 to 2460689 |

## CoRoT-18 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 34 | 32 | 4.1 | 0.15072 +0.00253 −0.00247 | 88.74 +0.87 −1.20 | 0.157 +0.143 −0.107 | 7.15 +0.14 −0.22 | 2.321 +0.038 −0.032 | 22718 +770 −740 | ok, 32 windows |

**All missions on one line:** 32 times over 6.1 yr; T0 2459372.717193 ± 0.000503, P 1.90008854 ± 1.1e-6 d; χ²ᵣ 0.7204, scatter 4.027 min (median error 4.1 min). No flag.

No period stands out in the O − C.

Period change (not significant): -65.41 ± 117 ms/yr (ΔBIC 3.152).

![O − C of CoRoT-18 b](figures/CoRoT-18_b_oc.svg)

**Transits and velocities in one fit** (27 velocities: SOPHIE · Hebrard 2011, 11; HARPS pre-2015 DRS G2 mask v3.5, 5; FIES · Hebrard 2011, 5; HARPS pre-2015 EGGS DRS G2 mask v3.5, 6): K 584.00 +15.10 −16.90 m/s, mass 3.5550 +0.3220 −0.2730 M Jup (1130.0 M⊕), e 0.014 +0.018 −0.010 (consistent with zero: under 0.0483 at 95%). The catalogue: K 590 m/s, 3.47 M Jup, e 0.08.

![CoRoT-18 b folded, TESS](figures/CoRoT-18_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** CoRoT-18 b subtracted; 46,142 points over 2220.61 d, white noise 19630 ppm; periods 0.5 to 43.471 d; the periodogram's noise floor is SNR 5.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.15981 d | 12660 | 1.96 | 6.938 | 3 | candidate |
| 41.30708 d | 15790 | 1.79 | 6.775 | 2 | alias (single event: one transit carries 54% of the SNR²) |
| 38.12961 d | 15790 | 1.79 | 6.775 | 2 | alias (single event: one transit carries 54% of the SNR²) |
| 37.17637 d | 15790 | 1.79 | 6.775 | 2 | untested (single event: one transit carries 54% of the SNR²) |
| 35.40607 d | 15790 | 1.79 | 6.775 | 2 | alias (single event: one transit carries 54% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

