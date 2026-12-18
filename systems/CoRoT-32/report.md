# CoRoT-32

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 220323515 | 3 | 2 min | 46,279 | 2458468 to 2460689 |

## CoRoT-32 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | folded (SNR 9.14) | — | 0.05675 +0.00276 −0.00312 | 89.38 +0.40 −0.58 | 0.174 +0.160 −0.111 | 16.26 +0.59 −0.59 | 3.259 +0.125 −0.126 | 3221 +320 −345 | ok, 8 windows |

TESS: too shallow to time transit by transit; all 12 transits folded at one period: T0 2459576.70620 ± 0.00366, P 6.7184219 ± 0.0000384 d, 2860 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (21 velocities: HARPS pre-2015, 21; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 201.5 m/s, mass < 1.333 M Jup (95%), e 0.572 +0.201 −0.353 (consistent with zero: under 0.838 at 95%). The catalogue: K 14 m/s, 0.15 M Jup.

![CoRoT-32 b folded, TESS](figures/CoRoT-32_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** CoRoT-32 b subtracted; 46,118 points over 2220.61 d, white noise 7657 ppm; periods 0.5 to 43.471 d; the periodogram's noise floor is SNR 5.58. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 40.10057 d | 8071 | 2.08 | 10.2 | 2 | alias (single event: one transit carries 61% of the SNR²) |
| 36.15625 d | 8071 | 2.08 | 10.2 | 2 | alias (single event: one transit carries 61% of the SNR²) |
| 42.41406 d | 8071 | 2.08 | 10.2 | 2 | alias (single event: one transit carries 61% of the SNR²) |
| 38.0264 d | 8071 | 2.08 | 10.2 | 2 | alias (single event: one transit carries 61% of the SNR²) |
| 23.97319 d | 6005 | 2.25 | 9.66 | 3 | alias (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 31, -3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.0σ (2635 and 7891 ppm): an eclipsing binary at 47.9464 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

