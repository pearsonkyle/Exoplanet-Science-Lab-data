# Kepler-1067

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 351910733 | 5 | 2 min | 81,026 | 2460313 to 2460559 |
| Kepler | kplr008804845 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1067 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 149 | not recovered (fold SNR 3.26) | — | — | — | — | — | — | — | not run |
| Kepler | 1740 | folded (SNR 12.4) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.26; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1874 transits folded at one period: T0 2455693.97520 ± 0.000956, P 0.7621270 ± 0.00000173 d, 52.3 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Kepler-1067 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 2.65) | — | — | — | — | — | — | — | not run |
| Kepler | 251 | folded (SNR 18.2) | — | 0.01389 +0.00064 −0.00061 | 87.98 +1.13 −0.91 | 0.513 +0.141 −0.260 | 14.38 +1.59 −1.71 | 2.541 +0.085 −0.098 | 193 +18 −17 | ok, 241 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.65; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 268 transits folded at one period: T0 2455695.93025 ± 0.00187, P 5.4258619 ± 0.000024 d, 197 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1067 c folded, Kepler](figures/Kepler-1067_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1067 b, Kepler-1067 c subtracted; 80,596 points over 246.343 d, white noise 11410 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 4.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.04258 d | 8717 | 0.821 | 6.287 | 4 | alias (single event: one transit carries 59% of the SNR²) |
| 67.59228 d | 7887 | 1.73 | 5.637 | 2 | candidate (single event: one transit carries 78% of the SNR²) |
| 2.011678 d | 1694 | 1.08 | 5.288 | 56 | candidate |
| 31.8293 d | 5277 | 1.25 | 5.285 | 5 | alias (single event: one transit carries 69% of the SNR²) |
| 39.38559 d | 5917 | 1.71 | 5.201 | 3 | candidate (single event: one transit carries 78% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1067 b, Kepler-1067 c subtracted; 64,554 points over 1459.45 d, white noise 214.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.91. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8363499 d | 24.03 | 7.77 | 9.373 | 1616 | threshold (inconsistent depths: χ²/dof 1.7) |
| 0.6999288 d | 23.91 | 5.74 | 8.823 | 1924 | threshold (inconsistent depths: χ²/dof 1.7) |
| 0.7958664 d | 19.75 | 7.05 | 7.533 | 1690 | threshold (inconsistent depths: χ²/dof 1.6) |
| 1.399814 d | 27.53 | 6.31 | 7.483 | 952 | threshold (inconsistent depths: χ²/dof 1.7) |
| 1.67272 d | 27.8 | 7.24 | 7.406 | 804 | threshold (inconsistent depths: χ²/dof 1.7) |

![Periodogram, Kepler](figures/residual_kepler.svg)

