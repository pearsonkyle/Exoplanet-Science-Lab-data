# TOI-1411

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 116483514 | 7 | 2 min | 94,191 | 2458739 to 2460452 |

## TOI-1411 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 93 | folded (SNR 22.6) | — | 0.01782 +0.00044 −0.00048 | 87.30 +1.14 −0.89 | 0.335 +0.094 −0.136 | 7.09 +0.26 −0.25 | 1.509 +0.019 −0.019 | 318 +16 −17 | ok, 93 windows |

TESS: too shallow to time transit by transit; all 125 transits folded at one period: T0 2459596.18489 ± 0.00131, P 1.4520519 ± 0.00000384 d, 324 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (27 velocities: Gaia RVS, 27): the sets are too coarse for this planet: K < 170.5 m/s, mass < 0.682 M Jup (95%), e held. The catalogue: K 1.55 m/s, 0.0062927 M Jup, e 0.

![TOI-1411 b folded, TESS](figures/TOI-1411_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1411 b subtracted; 93,772 points over 1713.64 d, white noise 661.1 ppm; periods 0.5 to 90.487 d; the periodogram's noise floor is SNR 7.65. Listed: 78.88976 d (2356 ppm, SNR 22, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 64.29586 d | 3420 | 4.57 | 27.66 | 2 | alias (single event: one transit carries 100% of the SNR²) |
| 59.7033 d | 3420 | 4.57 | 27.66 | 2 | alias (single event: one transit carries 100% of the SNR²) |
| 32.14793 d | 3420 | 4.57 | 27.66 | 2 | alias (single event: one transit carries 100% of the SNR²) |
| 71.37645 d | 2356 | 2.53 | 22.01 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 2, -10.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.0σ; odd/even depths differ by 13.9σ (3354 and 481 ppm): an eclipsing binary at 142.7529 d?) |
| 78.88976 d | 2356 | 2.53 | 22 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 2, -10.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.0σ; odd/even depths differ by 13.9σ (3353 and 481 ppm): an eclipsing binary at 157.7795 d?) |

![Periodogram, TESS](figures/residual_tess.svg)
