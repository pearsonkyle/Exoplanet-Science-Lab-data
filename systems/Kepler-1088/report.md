# Kepler-1088

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123316231 | 9 | 30 min, 2 min | 122,768 | 2458683 to 2460533 |
| Kepler | kplr006922710 | 19 | 29 min, 59 s | 191,391 | 2454954 to 2456424 |

## Kepler-1088 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 3.71) | — | — | — | — | — | — | — | not run |
| Kepler | 51 | folded (SNR 21.7) | — | 0.01067 +0.00029 −0.00032 | 89.26 +0.39 −0.28 | 0.428 +0.119 −0.207 | 33.33 +2.44 −2.42 | 4.854 +0.067 −0.088 | 114 +6 −7 | ok, 50 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.71; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 61 transits folded at one period: T0 2455695.61015 ± 0.00413, P 23.1273465 ± 0.000225 d, 104 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1088 b folded, Kepler](figures/Kepler-1088_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1088 b subtracted; 122,214 points over 1849.75 d, white noise 2168 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.55323 d | 758.6 | 6.05 | 7.057 | 3 | alias (single event: one transit carries 57% of the SNR²) |
| 37.83745 d | 1065 | 2.21 | 7.004 | 5 | candidate |
| 43.53073 d | 585.2 | 4.32 | 6.828 | 7 | candidate (one transit deviates (epoch 25, -2.8σ; another planet's transit or a gap's edge?)) |
| 86.17259 d | 1009 | 3.09 | 6.48 | 3 | candidate |
| 63.03423 d | 695.8 | 8.49 | 6.374 | 2 | candidate (single event: one transit carries 82% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1088 b subtracted; 190,898 points over 1470.42 d, white noise 68.55 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 69.38379 d | 56.98 | 12.4 | 11.2 | 18 | residue (inconsistent depths: χ²/dof 18.9; odd/even depths differ by 10.5σ; odd/even depths differ by 7.6σ (106 and 26 ppm): an eclipsing binary at 138.7676 d?) |
| 92.50255 d | 59 | 12.5 | 10.13 | 14 | residue (inconsistent depths: χ²/dof 10.8) |
| 27.75537 d | 37.22 | 8.1 | 9.581 | 48 | threshold (inconsistent depths: χ²/dof 5.3) |
| 77.62018 d | 62.34 | 6.97 | 8.847 | 16 | alias (single event: one transit carries 72% of the SNR²; inconsistent depths: χ²/dof 24.1) |
| 74.49456 d | 66.5 | 5.36 | 8.694 | 18 | threshold (single event: one transit carries 65% of the SNR²; inconsistent depths: χ²/dof 24.1) |

![Periodogram, Kepler](figures/residual_kepler.svg)

