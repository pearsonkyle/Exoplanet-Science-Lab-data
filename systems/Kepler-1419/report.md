# Kepler-1419

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137548281 | 2 | 2 min | 35,383 | 2460313 to 2460367 |
| Kepler | kplr002716801 | 16 | 29 min | 63,171 | 2455003 to 2456424 |

## Kepler-1419 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.41) | — | — | — | — | — | — | — | not run |
| Kepler | 31 | folded (SNR 9.98) | — | 0.02224 +0.00143 −0.00123 | 89.50 +0.33 −0.32 | 0.462 +0.191 −0.294 | 52.70 +5.22 −7.11 | 5.632 +0.285 −0.330 | 495 +66 −53 | ok, 31 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.41; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 34 transits folded at one period: T0 2455734.51518 ± 0.00575, P 42.5225406 ± 0.000596 d, 457 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1419 b folded, Kepler](figures/Kepler-1419_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1419 b subtracted; 35,173 points over 54.5766 d, white noise 69880 ppm; periods 0.5 to 27.288 d; the periodogram's noise floor is SNR 3.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.134124 d | 39980 | 0.759 | 5.486 | 7 | candidate |
| 5.912181 d | 20560 | 2.21 | 5.424 | 8 | candidate |
| 6.313372 d | 35130 | 0.779 | 5.306 | 8 | candidate (single event: one transit carries 50% of the SNR²) |
| 13.66032 d | 30280 | 2.81 | 5.303 | 3 | candidate |
| 0.536459 d | 11970 | 0.549 | 5.098 | 90 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1419 b subtracted; 62,997 points over 1421.19 d, white noise 771.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.476749 d | 166.2 | 3.83 | 6.396 | 134 | candidate |
| 25.23506 d | 471.9 | 0.938 | 5.722 | 0 |  (0 transits with data) |
| 24.31898 d | 426.7 | 1.09 | 5.684 | 13 | candidate |
| 14.68185 d | 280.9 | 1.43 | 5.489 | 80 | candidate |
| 2.795005 d | 216 | 0.46 | 5.392 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

