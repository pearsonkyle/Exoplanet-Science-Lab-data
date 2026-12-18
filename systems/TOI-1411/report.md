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

**TESS:** TOI-1411 b subtracted; 93,757 points over 1713.63 d, white noise 660.2 ppm; periods 0.5 to 90.487 d; the periodogram's noise floor is SNR 7.76. Listed: 78.89044 d (2409 ppm, SNR 22.04, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 64.29469 d | 3428 | 4.21 | 26.51 | 1 | alias (1 transit with data) |
| 59.70222 d | 3428 | 4.21 | 26.51 | 1 | alias (1 transit with data) |
| 32.14735 d | 3428 | 4.21 | 26.51 | 1 | alias (1 transit with data) |
| 71.37707 d | 2409 | 2.33 | 22.04 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 2, -10.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 12.5σ; odd/even depths differ by 13.6σ (3395 and 518 ppm): an eclipsing binary at 142.7541 d?) |
| 78.89044 d | 2409 | 2.33 | 22.04 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 2, -10.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 12.5σ; odd/even depths differ by 13.6σ (3395 and 518 ppm): an eclipsing binary at 157.7809 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

