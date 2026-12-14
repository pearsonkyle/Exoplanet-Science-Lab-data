# Kepler-1261

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48506742 | 3 | 2 min | 45,724 | 2460480 to 2460559 |
| Kepler | kplr011179076 | 14 | 29 min | 51,502 | 2454965 to 2456424 |

## Kepler-1261 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.66) | — | — | — | — | — | — | — | not run |
| Kepler | 22 | folded (SNR 13.8) | — | 0.02792 +0.00119 −0.00115 | 89.38 +0.06 −0.06 | 0.734 +0.038 −0.050 | 68.16 +3.31 −3.06 | 3.900 +0.178 −0.159 | 779 +68 −63 | ok, 22 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.66; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 27 transits folded at one period: T0 2455700.92700 ± 0.00326, P 48.4312310 ± 0.000375 d, 646 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1261 b folded, Kepler](figures/Kepler-1261_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1261 b subtracted; 45,472 points over 79.3178 d, white noise 31850 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.45935 d | 18100 | 0.899 | 5.489 | 4 | candidate |
| 5.4515 d | 10740 | 0.797 | 5.244 | 12 | candidate |
| 30.40904 d | 14000 | 2.54 | 5.116 | 2 | candidate (single event: one transit carries 50% of the SNR²) |
| 2.089009 d | 8817 | 0.441 | 4.913 | 28 | candidate |
| 26.35496 d | 16090 | 1.75 | 4.857 | 2 | candidate (single event: one transit carries 59% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1261 b subtracted; 51,339 points over 1459.45 d, white noise 527.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.472519 d | 229.8 | 0.821 | 6.233 | 0 |  (0 transits with data) |
| 15.45172 d | 375 | 0.73 | 6.112 | 0 |  (0 transits with data) |
| 31.84302 d | 359.3 | 1.71 | 5.924 | 31 | candidate |
| 8.071445 d | 226.2 | 0.999 | 5.905 | 10 | candidate |
| 4.909281 d | 200.1 | 0.721 | 5.824 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

