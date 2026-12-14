# Kepler-1258

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 279918915 | 11 | 30 min, 2 min | 148,323 | 2458683 to 2460559 |
| Kepler | kplr011752632 | 14 | 29 min | 51,504 | 2454965 to 2456424 |

## Kepler-1258 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 263 | not recovered (fold SNR 1.74) | — | — | — | — | — | — | — | not run |
| Kepler | 1085 | folded (SNR 19.6) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.74; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1140 transits folded at one period: T0 2455694.18990 ± 0.0017, P 0.9849468 ± 0.00000397 d, 67.1 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1258 b subtracted; 147,543 points over 1875.84 d, white noise 8290 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.84. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.35717 d | 20150 | 1.43 | 13.2 | 2 | threshold (single event: one transit carries 55% of the SNR²) |
| 65.51972 d | 18160 | 1.39 | 11.38 | 2 | alias (single event: one transit carries 64% of the SNR²) |
| 55.87972 d | 11370 | 1.43 | 10.65 | 3 | alias (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 37.7; odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (16803 and 8632 ppm): an eclipsing binary at 111.7594 d?) |
| 88.47649 d | 10320 | 1.31 | 9.738 | 3 | alias (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 44.4) |
| 82.10929 d | 9360 | 1.82 | 9.496 | 3 | alias (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 13, 3.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.4σ (15737 and 6468 ppm): an eclipsing binary at 164.2186 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1258 b subtracted; 51,354 points over 1459.45 d, white noise 198 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.258596 d | 74.19 | 0.948 | 5.654 | 0 |  (0 transits with data) |
| 2.081036 d | 41.45 | 0.744 | 5.163 | 0 |  (0 transits with data) |
| 1.378633 d | 39.07 | 0.547 | 5.146 | 0 |  (0 transits with data) |
| 1.11219 d | 35.22 | 0.512 | 5.005 | 0 |  (0 transits with data) |
| 0.6476034 d | 26.39 | 0.486 | 4.74 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

