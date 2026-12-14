# Kepler-1241

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 378013798 | 2 | 2 min | 36,670 | 2460313 to 2460367 |
| Kepler | kplr003354846 | 13 | 29 min | 50,193 | 2455003 to 2456424 |

## Kepler-1241 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.19) | — | — | — | — | — | — | — | not run |
| Kepler | 57 | folded (SNR 15.1) | — | 0.02426 +0.00089 −0.00088 | 89.56 +0.29 −0.31 | 0.265 +0.167 −0.172 | 34.54 +1.71 −1.85 | 4.015 +0.146 −0.139 | 588 +44 −42 | ok, 56 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.19; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 64 transits folded at one period: T0 2455710.61603 ± 0.00345, P 18.5525648 ± 0.000156 d, 576 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1241 b folded, Kepler](figures/Kepler-1241_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1241 b subtracted; 36,484 points over 54.5764 d, white noise 69820 ppm; periods 0.5 to 27.288 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.75311 d | 55680 | 0.665 | 6.541 | 5 | candidate (single event: one transit carries 52% of the SNR²) |
| 15.84296 d | 64970 | 0.575 | 6.423 | 4 | candidate (single event: one transit carries 61% of the SNR²) |
| 2.584952 d | 25680 | 0.766 | 6.347 | 19 | candidate |
| 1.173997 d | 9190 | 2.58 | 6.081 | 45 | candidate |
| 7.921731 d | 38400 | 0.835 | 6.01 | 7 | alias (single event: one transit carries 57% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1241 b subtracted; 50,031 points over 1421.19 d, white noise 733.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.645243 d | 264.7 | 1.17 | 5.846 | 48 | candidate |
| 5.314681 d | 222.8 | 1.06 | 5.61 | 32 | candidate |
| 13.65957 d | 414.6 | 0.673 | 5.361 | 0 |  (0 transits with data) |
| 3.822652 d | 190.8 | 0.911 | 5.29 | 0 |  (0 transits with data) |
| 3.930279 d | 166 | 1.22 | 5.221 | 109 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

