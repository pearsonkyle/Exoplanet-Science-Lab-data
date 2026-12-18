# NGTS-6

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 1528696 | 7 | 2 min | 110,019 | 2458438 to 2461345 |

## NGTS-6 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 183 | folded (SNR 69.6) | — | 0.32858 +0.16220 −0.12946 | 75.86 +2.06 −1.84 | 1.177 +0.177 −0.157 | 4.86 +0.11 −0.10 | 0.894 +0.017 −0.019 | 107964 +132900 −68317 | ok, 182 windows |

TESS: too shallow to time transit by transit; all 239 transits folded at one period: T0 2459892.03632 ± 0.000567, P 0.8820586 ± 5.96e-7 d, 10500 ppm in the fold.

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (15 velocities: CORALIE14 CORALIE · DRS 3.3.12, 15; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 10370 m/s, mass < 45.14 M Jup (95%), e 0.052 +0.062 −0.036 (consistent with zero: under 0.157 at 95%). The catalogue: K 322 m/s, 1.339 M Jup, e 0.

![NGTS-6 b folded, TESS](figures/NGTS-6_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** NGTS-6 b subtracted; 108,858 points over 2907.12 d, white noise 7320 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 62.82817 d | 3422 | 5.41 | 6.64 | 3 | candidate (single event: one transit carries 71% of the SNR²) |
| 67.57778 d | 3201 | 3.56 | 6.544 | 3 | candidate (single event: one transit carries 65% of the SNR²) |
| 75.66525 d | 3304 | 4.59 | 6.448 | 2 | alias (single event: one transit carries 70% of the SNR²) |
| 96.02854 d | 3222 | 4.59 | 6.311 | 2 | alias (single event: one transit carries 73% of the SNR²) |
| 53.28097 d | 3167 | 2.21 | 6.3 | 5 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

