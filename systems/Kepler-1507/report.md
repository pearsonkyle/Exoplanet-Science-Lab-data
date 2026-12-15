# Kepler-1507

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158786851 | 11 | 30 min, 2 min | 151,962 | 2458683 to 2460559 |
| Kepler | kplr009763612 | 18 | 29 min | 65,261 | 2454954 to 2456424 |

## Kepler-1507 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 2.72) | — | — | — | — | — | — | — | not run |
| Kepler | 89 | folded (SNR 8.73) | — | 0.00828 +0.00061 −0.00052 | 89.00 +0.26 −0.20 | 0.568 +0.101 −0.137 | 32.39 +1.10 −1.11 | 3.156 +0.267 −0.294 | 69 +10 −8 | ok, 87 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.72; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 92 transits folded at one period: T0 2455680.96153 ± 0.00295, P 16.0505083 ± 0.000111 d, 72.4 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1507 b folded, Kepler](figures/Kepler-1507_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1507 b subtracted; 151,261 points over 1875.84 d, white noise 4504 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.067662 d | 278 | 3.23 | 7.474 | 249 | threshold |
| 78.19841 d | 3460 | 1.62 | 6.734 | 3 | candidate (single event: one transit carries 62% of the SNR²) |
| 0.7117851 d | 218.4 | 2.84 | 6.653 | 371 | alias |
| 2.135376 d | 354.3 | 3 | 6.547 | 130 | alias |
| 74.56655 d | 3289 | 1.91 | 6.28 | 2 | candidate (single event: one transit carries 64% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1507 b subtracted; 64,962 points over 1470.42 d, white noise 111.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.69. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.90021 d | 151.9 | 9.36 | 12.5 | 14 | threshold (inconsistent depths: χ²/dof 38.3; odd/even depths differ by 3.5σ; odd/even depths differ by 4.6σ (228 and 116 ppm): an eclipsing binary at 197.8004 d?; odd/even transits offset by -297.4 min (4.7σ): an eccentric eclipsing binary at 197.8004 d?) |
| 72.33545 d | 146.3 | 7.27 | 12.13 | 18 | threshold (inconsistent depths: χ²/dof 17.4) |
| 74.22847 d | 141.7 | 6.84 | 12.11 | 19 | threshold (inconsistent depths: χ²/dof 27.8; odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (98 and 181 ppm): an eclipsing binary at 148.4569 d?) |
| 93.01065 d | 174.6 | 5.28 | 11.95 | 16 | threshold (inconsistent depths: χ²/dof 30.2) |
| 89.60613 d | 222.8 | 3.52 | 11.94 | 13 | threshold (inconsistent depths: χ²/dof 23.9; odd/even depths differ by 5.1σ; odd/even depths differ by 5.1σ (117 and 307 ppm): an eclipsing binary at 179.2123 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

