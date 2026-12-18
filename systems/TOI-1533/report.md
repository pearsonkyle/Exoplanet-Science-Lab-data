# TOI-1533

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 345143460 | 7 | 30 min, 2 min | 74,389 | 2458765 to 2460636 |

## TOI-1533 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 40 | folded (SNR 28.8) | — | 0.03172 +0.00073 −0.00068 | 86.95 +0.31 −0.29 | 0.609 +0.040 −0.044 | 11.44 +0.40 −0.36 | 2.030 +0.036 −0.040 | 1006 +47 −43 | ok, 40 windows |

TESS: too shallow to time transit by transit; all 54 transits folded at one period: T0 2459699.03347 ± 0.00171, P 3.6457921 ± 0.0000115 d, 987 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 2.103 +0.198 −0.204 g/cm³, every a/R★ from it): Rp/R★ 0.03170 +0.00075 −0.00070, i 86.91 +0.31 −0.29°, b 0.613 +0.038 −0.045, a/R★ 11.39 +0.35 −0.38. TOI-1533 c: a grazing transit; its Rp/R★ is a lower limit.

**Transits and velocities in one fit** (35 velocities: Gaia RVS, 35): the sets are too coarse for this planet: K < 229.5 m/s, mass < 1.611 M Jup (95%), e held. The catalogue: K 12.8 m/s, 0.08841249 M Jup, e 0.

![TOI-1533 b folded, TESS](figures/TOI-1533_b_tess_fold.svg)

## TOI-1533 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | folded (SNR 21.6) | — | 0.33263 +0.24413 −0.19495 | 86.18 +0.66 −0.78 | 1.274 +0.257 −0.207 | 19.20 +0.64 −0.59 | 1.224 +0.061 −0.054 | 110642 +222012 −91685 | ok, 16 windows |

TESS: too shallow to time transit by transit; all 27 transits folded at one period: T0 2459700.67196 ± 0.000769, P 8.0638200 ± 0.0000115 d, 1750 ppm in the fold.

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 2.103 +0.198 −0.204 g/cm³, every a/R★ from it): Rp/R★ 0.29230 +0.26095 −0.16253, i 86.31 +0.58 −0.82°, b 1.236 +0.270 −0.175, a/R★ 19.33 +0.59 −0.65. TOI-1533 c: a grazing transit; its Rp/R★ is a lower limit.

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the sets are too coarse for this planet: K < 636.5 m/s, mass < 5.767 M Jup (95%), e held. The catalogue: K 12.8 m/s, 0.11515648 M Jup, e 0.

![TOI-1533 c folded, TESS](figures/TOI-1533_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1533 b, TOI-1533 c subtracted; 73,952 points over 1871.28 d, white noise 1105 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 7.56. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 49.05991 d | 1006 | 6.09 | 11.59 | 2 | alias (single event: one transit carries 58% of the SNR²) |
| 52.12616 d | 1002 | 6.09 | 11.58 | 2 | alias (single event: one transit carries 58% of the SNR²) |
| 79.43033 d | 988.4 | 6.09 | 11.55 | 2 | alias (single event: one transit carries 59% of the SNR²; odd/even depths differ by 3.1σ (985 and 569 ppm): an eclipsing binary at 158.8607 d?) |
| 66.72196 d | 1012 | 6.04 | 11.48 | 2 | alias (single event: one transit carries 57% of the SNR²; odd/even depths differ by 3.1σ (987 and 568 ppm): an eclipsing binary at 133.4439 d?) |
| 59.57014 d | 659.2 | 6.6 | 11.41 | 3 | alias (single event: one transit carries 53% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

