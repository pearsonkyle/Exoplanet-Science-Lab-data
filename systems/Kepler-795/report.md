# Kepler-795

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122684233 | 7 | 30 min, 10 min, 2 min | 51,859 | 2458683 to 2460367 |
| Kepler | kplr003442055 | 17 | 29 min, 59 s | 115,438 | 2454954 to 2456424 |

## Kepler-795 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.6) | — | — | — | — | — | — | — | not run |
| Kepler | 42 | folded (SNR 32.2) | — | 0.01600 +0.00034 −0.00039 | 89.02 +0.11 −0.11 | 0.628 +0.043 −0.050 | 36.47 +1.63 −1.44 | 4.937 +0.117 −0.086 | 256 +11 −12 | ok, 43 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.6; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 48 transits folded at one period: T0 2455677.54420 ± 0.00421, P 29.6194683 ± 0.000294 d, 237 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-795 b folded, Kepler](figures/Kepler-795_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-795 b subtracted; 51,559 points over 1684.07 d, white noise 4708 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 21.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 61.76214 d | 87210 | 1.35 | 37.06 | 1 | alias (1 transit with data) |
| 92.64243 d | 86410 | 1.47 | 36.93 | 1 | threshold (1 transit with data) |
| 69.16575 d | 38930 | 2.44 | 29.03 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 62.7σ; another planet's transit or a gap's edge?)) |
| 79.04657 d | 33760 | 3.13 | 28.77 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 61.3σ; another planet's transit or a gap's edge?)) |
| 85.1272 d | 33760 | 3.13 | 28.74 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 61.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 65.5σ; odd/even depths differ by 67.6σ (5251 and 259156 ppm): an eclipsing binary at 170.2544 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-795 b subtracted; 115,118 points over 1470.42 d, white noise 134.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.53134 d | 125.9 | 0.634 | 6.939 | 2 | alias |
| 5.739765 d | 53.65 | 0.557 | 5.603 | 6 | candidate |
| 12.37088 d | 47.08 | 1.49 | 5.47 | 99 | candidate |
| 18.31201 d | 58.8 | 1.38 | 5.414 | 55 | alias |
| 2.284159 d | 31.1 | 0.587 | 5.3 | 16 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)
