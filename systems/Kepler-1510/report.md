# Kepler-1510

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr010881457 | 11 | 29 min | 41,905 | 2455185 to 2456424 |

## Kepler-1510 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 11 | folded (SNR 9.61) | — | 0.01947 +0.00111 −0.00105 | 89.71 +0.20 −0.19 | 0.334 +0.177 −0.218 | 64.10 +3.63 −4.10 | 9.636 +0.474 −0.496 | 379 +44 −40 | ok, 11 windows |

Kepler: too shallow to time transit by transit; all 13 transits folded at one period: T0 2455832.23678 ± 0.0102, P 84.7013037 ± 0.00241 d, 370 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1510 b folded, Kepler](figures/Kepler-1510_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1510 b subtracted; 41,763 points over 1238.54 d, white noise 480.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 32.43795 d | 353.3 | 1.9 | 6.017 | 23 | candidate |
| 5.24402 d | 203.5 | 0.623 | 5.389 | 0 |  (0 transits with data) |
| 20.40051 d | 214 | 2.17 | 5.163 | 40 | candidate |
| 33.05672 d | 193.8 | 4.19 | 5.098 | 25 | alias |
| 66.11275 d | 359.7 | 2.62 | 5.018 | 11 | candidate (single event: one transit carries 54% of the SNR²; odd/even depths differ by 3.6σ) |

![Periodogram, Kepler](figures/residual_kepler.svg)

