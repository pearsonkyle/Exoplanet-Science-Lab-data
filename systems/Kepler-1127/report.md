# Kepler-1127

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 275569511 | 2 | 2 min | 36,453 | 2460507 to 2460559 |
| Kepler | kplr007204981 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1127 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 2.98) | — | — | — | — | — | — | — | not run |
| Kepler | 256 | folded (SNR 21.2) | — | 0.01530 +0.00052 −0.00050 | 88.42 +1.00 −1.12 | 0.370 +0.195 −0.225 | 13.45 +0.89 −1.45 | 2.742 +0.068 −0.054 | 234 +16 −15 | ok, 253 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.98; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 283 transits folded at one period: T0 2455692.59549 ± 0.00234, P 5.1233080 ± 0.0000285 d, 231 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1127 b folded, Kepler](figures/Kepler-1127_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1127 b subtracted; 36,293 points over 52.6538 d, white noise 28880 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.96. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.034797 d | 10030 | 1.08 | 5.499 | 10 | residue |
| 6.391221 d | 13490 | 0.746 | 5.448 | 8 | candidate |
| 8.232204 d | 13720 | 0.999 | 5.232 | 7 | candidate |
| 2.95044 d | 8597 | 0.737 | 5.173 | 18 | candidate |
| 11.80789 d | 10450 | 1.69 | 5.016 | 5 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1127 b subtracted; 64,554 points over 1459.41 d, white noise 364.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.092624 d | 77.66 | 1.28 | 5.571 | 191 | candidate |
| 5.655308 d | 97.3 | 1.13 | 5.484 | 64 | candidate |
| 1.926723 d | 113.6 | 0.271 | 5.397 | 0 |  (0 transits with data) |
| 4.435081 d | 95.38 | 0.845 | 5.249 | 0 |  (0 transits with data) |
| 0.6337976 d | 59.32 | 0.311 | 5.238 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

