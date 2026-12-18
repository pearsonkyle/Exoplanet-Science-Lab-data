# OGLE-TR-10

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 130150682 | 3 | 2 min | 47,893 | 2459362 to 2460829 |

## OGLE-TR-10 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | not recovered (fold SNR 4.66) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.66; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** OGLE-TR-10 b subtracted; 47,625 points over 1466.85 d, white noise 174100 ppm; periods 0.5 to 49.67 d; the periodogram's noise floor is SNR 4.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 43.61769 d | 108100 | 7.56 | 9.47 | 2 | alias (single event: one transit carries 53% of the SNR²; odd/even depths differ by 3.3σ (90321 and 184637 ppm): an eclipsing binary at 87.2354 d?) |
| 41.12525 d | 108000 | 7.56 | 9.47 | 2 | alias (single event: one transit carries 53% of the SNR²; odd/even depths differ by 3.3σ (90322 and 184540 ppm): an eclipsing binary at 82.2505 d?) |
| 44.98074 d | 107700 | 7.56 | 9.455 | 2 | untested (single event: one transit carries 53% of the SNR²) |
| 42.33481 d | 107700 | 7.56 | 9.455 | 2 | alias (single event: one transit carries 53% of the SNR²) |
| 39.98349 d | 94160 | 6.75 | 8.449 | 3 | alias (single event: one transit carries 54% of the SNR²; odd/even depths differ by 5.8σ (5273 and 112661 ppm): an eclipsing binary at 79.9670 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

