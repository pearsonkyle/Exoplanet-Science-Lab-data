# HATS-66

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 52689469 | 5 | 2 min | 79,469 | 2459202 to 2461345 |

## HATS-66 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 39 | folded (SNR 22.6) | — | 0.07263 +0.00176 −0.00187 | 87.56 +1.39 −1.12 | 0.236 +0.100 −0.135 | 5.51 +0.12 −0.11 | 4.578 +0.076 −0.080 | 5275 +259 −269 | ok, 39 windows |

TESS: too shallow to time transit by transit; all 45 transits folded at one period: T0 2460273.27367 ± 0.00394, P 3.1414347 ± 0.00002 d, 4980 ppm in the fold.

**Timing:** no transit could be timed one by one.

![HATS-66 b folded, TESS](figures/HATS-66_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-66 b subtracted; 78,906 points over 2143.5 d, white noise 10240 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 5.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.8192 d | 9660 | 2.25 | 8.386 | 2 | candidate (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 30, 2.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.1σ (5503 and 14988 ppm): an eclipsing binary at 135.6384 d?) |
| 78.0164 d | 4114 | 9.36 | 8.21 | 2 | candidate (single event: one transit carries 75% of the SNR²) |
| 45.8317 d | 8348 | 4.05 | 8.048 | 2 | candidate (single event: one transit carries 84% of the SNR²; odd/even depths differ by 3.0σ (11695 and 5272 ppm): an eclipsing binary at 91.6634 d?) |
| 29.05811 d | 7437 | 3.7 | 7.392 | 2 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 71, 2.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.9σ (11802 and 3843 ppm): an eclipsing binary at 58.1162 d?) |
| 16.07563 d | 2868 | 8.18 | 7.11 | 5 | candidate (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 2, -3.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

