# Qatar-6

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 311133118 | 3 | 2 min | 23,945 | 2459665 to 2460424 |

## Qatar-6 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | 8 | 0.526 | 0.16063 +0.01643 −0.00835 | 85.77 +0.19 −0.31 | 0.904 +0.037 −0.023 | 12.24 +0.27 −0.35 | 1.601 +0.018 −0.018 | 25801 +5550 −2613 | ok, 8 windows |

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**All missions on one line:** 8 times over 2.0 yr; T0 2459880.741375 ± 0.000126, P 3.50620286 ± 1.4e-6 d; χ²ᵣ 0.7837, scatter 0.4042 min (median error 0.526 min). No flag.

Period change (not significant): 430.3 ± 2820 ms/yr (ΔBIC 2.056).

![O − C of Qatar-6 b](figures/Qatar-6_b_oc.svg)

**Transits and velocities in one fit** (47 velocities: Gaia RVS, 47): the sets are too coarse for this planet: K < 472.2 m/s, mass < 3.119 M Jup (95%), e held. The catalogue: K 101.6 m/s, 0.668 M Jup, e 0.

**Long baseline:** 14 times over 7.219 yr (literature 6, TESS 8): dP/dt 22.35 ± 39.9 ms/yr (ΔBIC 2.325). No flag; Q′★ above 8.8e+1 (95%) if the planet raises the tide.

![All published times of Qatar-6 b](figures/Qatar-6_b_baseline.svg)

![Qatar-6 b folded, TESS](figures/Qatar-6_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Qatar-6 b subtracted; 23,772 points over 758.239 d, white noise 1376 ppm; periods 0.5 to 26.371 d; the periodogram's noise floor is SNR 5.89. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.28748 d | 2300 | 1.34 | 9.127 | 2 | untested (single event: one transit carries 77% of the SNR²) |
| 19.53194 d | 3814 | 0.868 | 9.014 | 1 |  (1 transit with data) |
| 14.81767 d | 933.9 | 6.22 | 8.564 | 3 | candidate (single event: one transit carries 56% of the SNR²) |
| 13.34557 d | 1048 | 3.06 | 7.749 | 3 | untested |
| 6.672823 d | 909.7 | 2.87 | 7.027 | 4 | alias (odd/even depths differ by 3.5σ; odd/even depths differ by 4.0σ (72 and 1103 ppm): an eclipsing binary at 13.3456 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

