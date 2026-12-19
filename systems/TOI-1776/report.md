# TOI-1776

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 21535395 | 2 | 2 min | 34,020 | 2458870 to 2459636 |

## TOI-1776 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | folded (SNR 9.09) | — | 0.01201 +0.00081 −0.00079 | 85.76 +0.83 −0.60 | 0.630 +0.085 −0.110 | 8.58 +0.32 −0.29 | 1.989 +0.156 −0.192 | 144 +20 −18 | ok, 18 windows |

TESS: too shallow to time transit by transit; all 20 transits folded at one period: T0 2459252.27965 ± 0.00209, P 2.7998864 ± 0.0000265 d, 145 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (46 velocities: Gaia RVS, 46): the sets are too coarse for this planet: K < 122.4 m/s, mass < 0.8013 M Jup (95%), e held. The catalogue: K 0.68 m/s, 0.00440489 M Jup, e 0.

![TOI-1776 b folded, TESS](figures/TOI-1776_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1776 b subtracted; 33,903 points over 765.513 d, white noise 368.9 ppm; periods 0.5 to 36.8 d; the periodogram's noise floor is SNR 4.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.26896 d | 196.2 | 1.33 | 5.962 | 5 | alias (odd/even depths differ by 3.0σ (324 and 119 ppm): an eclipsing binary at 24.5379 d?) |
| 4.957377 d | 108 | 2.09 | 5.447 | 9 | candidate |
| 8.466998 d | 213.9 | 0.822 | 5.351 | 5 | candidate (single event: one transit carries 51% of the SNR²) |
| 2.431707 d | 127.3 | 0.588 | 5.196 | 19 | candidate |
| 1.632106 d | 50.84 | 2.44 | 5.005 | 29 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

