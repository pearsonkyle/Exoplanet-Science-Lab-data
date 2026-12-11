# Kepler-1013

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008426567 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1013 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 68 | folded (SNR 29.2) | — | 0.02316 +0.00057 −0.00067 | 89.10 +0.14 −0.13 | 0.581 +0.056 −0.074 | 36.74 +1.88 −1.59 | 3.301 +0.115 −0.080 | 537 +27 −30 | ok, 68 windows |

Kepler: too shallow to time transit by transit; all 77 transits folded at one period: T0 2455695.61272 ± 0.00276, P 18.9305540 ± 0.000124 d, 504 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1013 b folded, Kepler](figures/Kepler-1013_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1013 b subtracted; 64,570 points over 1459.45 d, white noise 245 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.02935 d | 307.4 | 2.96 | 8.807 | 18 | threshold (single event: one transit carries 57% of the SNR²; inconsistent depths: χ²/dof 10.4) |
| 35.16142 d | 131.2 | 5.85 | 8.719 | 40 | threshold (inconsistent depths: χ²/dof 4.6) |
| 82.0352 d | 142.1 | 10.1 | 8.024 | 14 | alias (inconsistent depths: χ²/dof 12.3; odd/even depths differ by 3.8σ; odd/even depths differ by 3.7σ (205 and 71 ppm): an eclipsing binary at 164.0704 d?) |
| 49.19005 d | 128.8 | 6.67 | 8.012 | 29 | threshold (inconsistent depths: χ²/dof 8.8) |
| 60.83171 d | 113.2 | 9.7 | 7.733 | 22 | candidate (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 15.4) |

![Periodogram, Kepler](figures/residual_kepler.svg)

