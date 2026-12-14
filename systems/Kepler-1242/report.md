# Kepler-1242

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120317833 | 7 | 2 min | 122,707 | 2459391 to 2460533 |
| Kepler | kplr005857540 | 10 | 29 min | 40,345 | 2455185 to 2456391 |

## Kepler-1242 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 3.64) | — | — | — | — | — | — | — | not run |
| Kepler | 59 | folded (SNR 22.6) | — | 0.02802 +0.00079 −0.00093 | 88.94 +0.19 −0.16 | 0.556 +0.056 −0.079 | 29.97 +1.44 −1.41 | 3.007 +0.082 −0.065 | 785 +45 −51 | ok, 57 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.64; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 70 transits folded at one period: T0 2455786.13115 ± 0.00265, P 13.6279086 ± 0.000104 d, 723 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1242 b folded, Kepler](figures/Kepler-1242_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1242 b subtracted; 122,143 points over 1142.48 d, white noise 60360 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 5.98. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.2762 d | 76720 | 1.44 | 8.062 | 2 | candidate (single event: one transit carries 73% of the SNR²) |
| 86.48107 d | 51990 | 1.44 | 7.937 | 3 | candidate (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 10, 3.6σ; another planet's transit or a gap's edge?)) |
| 57.65405 d | 51990 | 1.44 | 7.937 | 3 | candidate (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 15, 3.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.0σ (103910 and 39089 ppm): an eclipsing binary at 115.3081 d?) |
| 95.88353 d | 68520 | 1.56 | 7.85 | 2 | alias (single event: one transit carries 73% of the SNR²) |
| 78.52703 d | 68460 | 1.56 | 7.787 | 2 | candidate (single event: one transit carries 74% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1242 b subtracted; 40,226 points over 1205.5 d, white noise 480.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.40104 d | 531.1 | 4.82 | 7.308 | 8 | candidate (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 7, 4.5σ; another planet's transit or a gap's edge?)) |
| 41.04074 d | 290.2 | 3.66 | 5.926 | 19 | candidate |
| 94.48962 d | 507.9 | 3.08 | 5.441 | 7 | candidate (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 7, 4.2σ; another planet's transit or a gap's edge?)) |
| 5.771899 d | 119.4 | 2.61 | 5.437 | 147 | candidate |
| 7.803797 d | 154.3 | 1.94 | 4.988 | 104 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

