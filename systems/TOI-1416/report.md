# TOI-1416

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158025009 | 4 | 2 min | 44,981 | 2458739 to 2460424 |

## TOI-1416 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 58 | folded (SNR 19.6) | — | 0.01808 +0.00054 −0.00052 | 86.58 +1.81 −1.36 | 0.316 +0.110 −0.163 | 5.27 +0.19 −0.20 | 1.508 +0.034 −0.034 | 327 +20 −18 | ok, 58 windows |

TESS: too shallow to time transit by transit; all 100 transits folded at one period: T0 2459581.35969 ± 0.00127, P 1.0697540 ± 0.00000279 d, 348 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (36 velocities: Gaia RVS, 36): the sets are too coarse for this planet: K < 216.5 m/s, mass < 0.9528 M Jup (95%), e held. The catalogue: K 2.52 m/s, 0.0109493 M Jup, e 0.

![TOI-1416 b folded, TESS](figures/TOI-1416_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1416 b subtracted; 44,760 points over 1684.86 d, white noise 649.3 ppm; periods 0.5 to 42.047 d; the periodogram's noise floor is SNR 5.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 34.03796 d | 244.3 | 4.24 | 6.433 | 3 | candidate (single event: one transit carries 53% of the SNR²) |
| 32.20511 d | 289.3 | 4.24 | 6.185 | 2 | candidate (single event: one transit carries 61% of the SNR²) |
| 41.15098 d | 289.2 | 4.24 | 6.184 | 2 | alias (single event: one transit carries 61% of the SNR²) |
| 27.43399 d | 289.2 | 4.24 | 6.184 | 2 | candidate (single event: one transit carries 61% of the SNR²) |
| 38.98514 d | 289.2 | 4.24 | 6.184 | 2 | candidate (single event: one transit carries 61% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

