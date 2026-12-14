# Kepler-1180

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271966200 | 2 | 2 min | 36,548 | 2460507 to 2460559 |
| Kepler | kplr007542813 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1180 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.76) | — | — | — | — | — | — | — | not run |
| Kepler | 81 | folded (SNR 16.3) | — | 0.01442 +0.00047 −0.00049 | 89.29 +0.49 −0.72 | 0.284 +0.226 −0.196 | 22.59 +1.07 −2.21 | 5.533 +0.109 −0.128 | 208 +14 −14 | ok, 79 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.76; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 87 transits folded at one period: T0 2455697.83530 ± 0.00482, P 16.8600820 ± 0.000193 d, 193 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1180 b folded, Kepler](figures/Kepler-1180_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1180 b subtracted; 36,400 points over 52.654 d, white noise 31150 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8355259 d | 5256 | 0.677 | 5.126 | 62 | candidate |
| 12.63807 d | 16310 | 1.17 | 4.971 | 4 | residue |
| 3.772796 d | 8581 | 1.01 | 4.916 | 14 | candidate |
| 15.42979 d | 15120 | 1.55 | 4.884 | 3 | candidate (single event: one transit carries 50% of the SNR²) |
| 2.154028 d | 6625 | 0.945 | 4.744 | 24 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1180 b subtracted; 64,569 points over 1459.45 d, white noise 311.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.819952 d | 143.5 | 0.458 | 5.24 | 0 |  (0 transits with data) |
| 8.547893 d | 86.18 | 1.37 | 5.172 | 101 | candidate |
| 1.045475 d | 36.53 | 0.951 | 5.166 | 0 |  (0 transits with data) |
| 13.77241 d | 106.6 | 1.48 | 5.144 | 89 | candidate |
| 12.50434 d | 100.4 | 1.38 | 5.059 | 83 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

