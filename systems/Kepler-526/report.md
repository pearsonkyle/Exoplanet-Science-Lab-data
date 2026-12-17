# Kepler-526

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273377282 | 9 | 30 min, 2 min, 3 min | 118,183 | 2458683 to 2460559 |
| Kepler | kplr010290666 | 16 | 29 min, 59 s | 172,324 | 2454954 to 2456424 |

## Kepler-526 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 44 | not recovered (fold SNR 3.36) | — | — | — | — | — | — | — | not run |
| Kepler | 178 | folded (SNR 57.3) | — | 0.01390 +0.00017 −0.00018 | 89.51 +0.36 −0.50 | 0.089 +0.090 −0.065 | 10.40 +0.12 −0.15 | 4.044 +0.046 −0.038 | 193 +5 −5 | ok, 178 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.36; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 199 transits folded at one period: T0 2455687.40045 ± 0.0035, P 5.4584870 ± 0.000045 d, 206 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-526 b folded, Kepler](figures/Kepler-526_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-526 b subtracted; 117,640 points over 1875.84 d, white noise 4866 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.64. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.00404 d | 3347 | 2.02 | 6.573 | 3 | alias (single event: one transit carries 50% of the SNR²) |
| 46.94752 d | 2207 | 2.6 | 6.412 | 5 | candidate |
| 71.39999 d | 3624 | 2.21 | 6.318 | 2 | candidate (single event: one transit carries 55% of the SNR²) |
| 56.03518 d | 2336 | 2.61 | 5.885 | 3 | candidate (single event: one transit carries 52% of the SNR²) |
| 77.7428 d | 2149 | 2.02 | 5.686 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-526 b subtracted; 171,904 points over 1470.42 d, white noise 121.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.23. Listed: 6.866905 d (37.91 ppm, SNR 9.283, 144 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.866905 d | 37.91 | 3.75 | 9.283 | 144 | threshold |
| 3.433427 d | 21 | 3.86 | 7.333 | 284 | alias (odd/even depths differ by 5.7σ; odd/even depths differ by 5.7σ (5 and 38 ppm): an eclipsing binary at 6.8669 d?) |
| 13.73389 d | 36.46 | 4.36 | 6.842 | 73 | alias |
| 2.54116 d | 14.44 | 3.91 | 5.913 | 389 | alias |
| 4.334355 d | 36.69 | 0.914 | 5.633 | 21 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

