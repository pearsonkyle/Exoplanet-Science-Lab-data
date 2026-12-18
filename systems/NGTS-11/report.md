# NGTS-11

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 54002556 | 4 | 30 min, 2 min | 57,411 | 2458386 to 2461318 |

## NGTS-11 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | 5 | 2.19 | 0.09960 +0.00139 −0.00142 | 89.08 +0.05 −0.04 | 0.783 +0.017 −0.021 | 52.98 +1.47 −1.50 | 3.669 +0.057 −0.064 | 9920 +279 −281 | ok, 5 windows |

**All missions on one line:** 5 times over 8.0 yr; T0 2460163.506541 ± 0.000673, P 35.45600077 ± 2.1e-5 d; χ²ᵣ 0.7825, scatter 1.448 min (median error 2.19 min). No flag.

![O − C of NGTS-11 b](figures/NGTS-11_b_oc.svg)

**Transits and velocities in one fit** (38 velocities: Gaia RVS, 38): the sets are too coarse for this planet: K < 987.9 m/s, mass < 14.28 M Jup (95%), e held. The catalogue: K 21.2 m/s, 0.344 M Jup, e 0.13.

![NGTS-11 b folded, TESS](figures/NGTS-11_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** NGTS-11 b, TOI-1847.02 subtracted; 56,941 points over 2932.27 d, white noise 2435 ppm; periods 0.5 to 64.843 d; the periodogram's noise floor is SNR 7.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.7727 d | 2426 | 2.28 | 20.94 | 10 | residue |
| 6.386356 d | 1613 | 2.32 | 17.24 | 15 | residue (inconsistent depths: χ²/dof 11.5; odd/even depths differ by 12.1σ; odd/even depths differ by 11.9σ (73 and 2423 ppm): an eclipsing binary at 12.7727 d?) |
| 25.54537 d | 2555 | 2.34 | 16.41 | 5 | residue (secondary eclipse at phase 0.500, 87% of the transit's depth (SNR 13.2): a companion that bright is a star (eclipsing binary)) |
| 51.09075 d | 2665 | 2.3 | 15.24 | 4 | residue (secondary eclipse at phase 0.750, 78% of the transit's depth (SNR 9.5): a companion that bright is a star (eclipsing binary)) |
| 4.257569 d | 979.9 | 2.57 | 14.06 | 23 | residue (inconsistent depths: χ²/dof 12.3) |

![Periodogram, TESS](figures/residual_tess.svg)

