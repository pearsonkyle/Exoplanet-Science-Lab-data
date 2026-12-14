# Kepler-1121

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 28230581 | 12 | 30 min, 2 min, 3 min | 163,537 | 2458683 to 2460584 |
| Kepler | kplr010617017 | 21 | 29 min, 59 s | 404,239 | 2454954 to 2456424 |

## Kepler-1121 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | not recovered (fold SNR 3.52) | — | — | — | — | — | — | — | not run |
| Kepler | 84 | folded (SNR 21.4) | — | 0.00901 +0.00042 −0.00035 | 88.44 +1.00 −1.19 | 0.453 +0.215 −0.275 | 16.67 +1.60 −2.77 | 5.455 +0.139 −0.138 | 81 +8 −6 | ok, 83 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.52; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 91 transits folded at one period: T0 2455687.34092 ± 0.00457, P 13.1515627 ± 0.000142 d, 80.6 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1121 b folded, Kepler](figures/Kepler-1121_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1121 b subtracted; 162,865 points over 1900.95 d, white noise 2585 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5364471 d | 91.88 | 7.64 | 10.4 | 581 | threshold (inconsistent depths: χ²/dof 1.4) |
| 1.071971 d | 118.3 | 6.41 | 8.566 | 290 | candidate (inconsistent depths: χ²/dof 1.4) |
| 85.33695 d | 2102 | 2.12 | 8.029 | 3 | candidate (single event: one transit carries 66% of the SNR²) |
| 1.607888 d | 128.4 | 6.34 | 7.54 | 191 | alias |
| 2.143921 d | 128 | 6.75 | 6.834 | 147 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1121 b subtracted; 402,024 points over 1470.42 d, white noise 73.18 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.81. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 57.99751 d | 92.06 | 2.37 | 7.926 | 17 | alias (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 19, 11.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.6σ (145 and 59 ppm): an eclipsing binary at 115.9950 d?) |
| 86.16195 d | 72.98 | 4.84 | 7.417 | 13 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 13, 9.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.5σ (112 and 42 ppm): an eclipsing binary at 172.3239 d?) |
| 78.79608 d | 87.55 | 2.62 | 6.971 | 13 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 14, 11.6σ; another planet's transit or a gap's edge?)) |
| 36.38601 d | 43.51 | 5.19 | 6.805 | 29 | alias (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 31, 10.2σ; another planet's transit or a gap's edge?)) |
| 41.42328 d | 54.33 | 2.71 | 6.324 | 27 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 27, 12.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ; odd/even depths differ by 3.0σ (79 and 28 ppm): an eclipsing binary at 82.8466 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

