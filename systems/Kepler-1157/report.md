# Kepler-1157

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164460347 | 3 | 2 min | 46,487 | 2460313 to 2460533 |
| Kepler | kplr007802719 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1157 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 3) | — | — | — | — | — | — | — | not run |
| Kepler | 301 | folded (SNR 17.2) | — | 0.01154 +0.00040 −0.00041 | 89.40 +0.41 −0.53 | 0.150 +0.127 −0.101 | 14.28 +0.38 −0.40 | 2.373 +0.062 −0.060 | 133 +9 −9 | ok, 231 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 325 transits folded at one period: T0 2455696.18195 ± 0.00205, P 4.4574270 ± 0.0000217 d, 131 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1157 b folded, Kepler](figures/Kepler-1157_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1157 b subtracted; 46,190 points over 220.278 d, white noise 9322 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 4.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.546102 d | 2536 | 0.445 | 5.644 | 42 | candidate |
| 12.30163 d | 5632 | 0.887 | 5.342 | 4 | candidate |
| 3.230913 d | 4133 | 0.315 | 5.313 | 20 | candidate |
| 0.9947762 d | 1424 | 0.771 | 5.138 | 64 | candidate |
| 6.150566 d | 4599 | 0.418 | 5.108 | 11 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1157 b subtracted; 64,580 points over 1459.45 d, white noise 253.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.231342 d | 103.9 | 0.311 | 5.858 | 0 |  (0 transits with data) |
| 2.069384 d | 78.34 | 0.325 | 5.607 | 0 |  (0 transits with data) |
| 3.78585 d | 73.35 | 0.65 | 5.48 | 0 |  (0 transits with data) |
| 2.262993 d | 55.19 | 0.595 | 5.185 | 0 |  (0 transits with data) |
| 1.487262 d | 36.08 | 0.878 | 5.038 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

