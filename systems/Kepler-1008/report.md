# Kepler-1008

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272491981 | 9 | 30 min, 10 min, 2 min | 86,982 | 2458683 to 2460559 |
| Kepler | kplr008766650 | 18 | 29 min | 65,262 | 2454954 to 2456424 |

## Kepler-1008 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 2.84) | — | — | — | — | — | — | — | not run |
| Kepler | 106 | folded (SNR 33.9) | — | 0.01396 +0.00033 −0.00034 | 89.02 +0.23 −0.18 | 0.464 +0.066 −0.094 | 27.20 +1.16 −1.03 | 3.152 +0.057 −0.044 | 195 +9 −9 | ok, 104 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.84; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 118 transits folded at one period: T0 2455690.85717 ± 0.00271, P 12.4393169 ± 0.0000794 d, 191 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1008 b folded, Kepler](figures/Kepler-1008_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1008 b subtracted; 86,582 points over 1875.84 d, white noise 3783 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.89. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.32761 d | 507600 | 0.279 | 76.98 | 0 | alias (0 transits with data) |
| 89.10461 d | 508400 | 0.275 | 76.98 | 0 | threshold (0 transits with data) |
| 71.28054 d | 504200 | 0.303 | 76.98 | 0 | alias (0 transits with data) |
| 99.25627 d | 504100 | 0.275 | 76.98 | 0 | alias (0 transits with data) |
| 74.31568 d | 503600 | 0.322 | 76.98 | 0 | alias (0 transits with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1008 b subtracted; 64,970 points over 1470.42 d, white noise 126.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 55.97903 d | 95.19 | 6.32 | 11.92 | 25 | residue (inconsistent depths: χ²/dof 18.9; odd/even depths differ by 12.4σ; odd/even depths differ by 11.5σ (190 and 4 ppm): an eclipsing binary at 111.9581 d?) |
| 74.55028 d | 124.3 | 4.63 | 11.81 | 20 | residue (inconsistent depths: χ²/dof 12.5) |
| 62.17322 d | 89.02 | 7.1 | 11.44 | 23 | residue (inconsistent depths: χ²/dof 13.8; odd/even transits offset by -56.7 min (3.4σ): an eccentric eclipsing binary at 124.3464 d?) |
| 93.24962 d | 128.7 | 4.18 | 10.33 | 15 | residue (inconsistent depths: χ²/dof 8.6; odd/even depths differ by 6.5σ; odd/even depths differ by 6.4σ (202 and 41 ppm): an eclipsing binary at 186.4992 d?) |
| 63.7588 d | 94.45 | 4.78 | 9.525 | 22 | alias (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 14.0; odd/even depths differ by 5.0σ; odd/even depths differ by 5.1σ (42 and 143 ppm): an eclipsing binary at 127.5176 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

