# EPIC 201427007

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 66664249 | 1 | 2 min | 10,084 | 2460775 to 2460799 |
| K2 | ktwo201427007 | 1 | 29 min | 2,375 | 2457583 to 2457652 |

## EPIC 201427007 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 3.59) | — | — | — | — | — | — | — | not run |
| K2 | 70 | folded (SNR 8.59) | — | 0.01399 +0.00124 −0.00111 | 84.29 +3.88 −4.52 | 0.331 +0.248 −0.224 | 3.29 +0.16 −0.17 | 1.605 +0.129 −0.168 | 196 +36 −30 | ok, 63 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.59; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 95 transits folded at one period: T0 2457617.13613 ± 0.00161, P 0.7210722 ± 0.0000582 d, 256 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (8 velocities: Gaia RVS, 8): the sets are too coarse for this planet: K < 37580 m/s, mass < 170.1 M Jup (95%), e held.

![EPIC 201427007 b folded, K2](figures/EPIC_201427007_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** EPIC 201427007 b subtracted; 9,994 points over 23.5129 d, white noise 11820 ppm; periods 0.5 to 9.2636 d; the periodogram's noise floor is SNR 3.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.419098 d | 9303 | 0.294 | 6.876 | 10 | candidate |
| 0.7096236 d | 5481 | 0.308 | 5.869 | 20 | residue (odd/even depths differ by 3.5σ) |
| 1.023583 d | 6015 | 0.348 | 5.613 | 14 | candidate |
| 0.7651075 d | 4148 | 0.478 | 5.334 | 19 | unstable |
| 5.381027 d | 7887 | 0.765 | 5.274 | 4 | candidate (single event: one transit carries 50% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** EPIC 201427007 b subtracted; 2,306 points over 69.0389 d, white noise 229.5 ppm; periods 0.5 to 30.216 d; the periodogram's noise floor is SNR 5.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 23.09581 d | 2481 | 4.24 | 18.4 | 2 | residue (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 1, -3.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 5.6σ (1726 and 3283 ppm): an eclipsing binary at 46.1916 d?) |
| 15.73303 d | 3311 | 3.33 | 18.39 | 1 |  (1 transit with data) |
| 12.47243 d | 3132 | 1.6 | 17.24 | 1 | threshold (1 transit with data) |
| 7.839711 d | 3599 | 1 | 15 | 0 | alias (0 transits with data) |
| 15.08321 d | 2633 | 1.17 | 14.32 | 0 | residue (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

