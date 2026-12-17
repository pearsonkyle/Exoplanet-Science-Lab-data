# Kepler-898

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158272820 | 2 | 2 min | 29,593 | 2460480 to 2460559 |
| Kepler | kplr009941066 | 17 | 29 min | 64,791 | 2454965 to 2456424 |

## Kepler-898 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 1.89) | — | — | — | — | — | — | — | not run |
| Kepler | 231 | folded (SNR 19.4) | — | 0.01967 +0.00056 −0.00053 | 89.46 +0.37 −0.48 | 0.169 +0.140 −0.115 | 17.68 +0.39 −0.54 | 2.542 +0.042 −0.051 | 387 +22 −20 | ok, 207 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.89; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 246 transits folded at one period: T0 2455692.33893 ± 0.00206, P 5.8706453 ± 0.0000287 d, 388 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-898 b folded, Kepler](figures/Kepler-898_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-898 b subtracted; 29,431 points over 79.3179 d, white noise 46710 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 3.64. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.10315 d | 71700 | 3.38 | 13.11 | 1 | alias (1 transit with data) |
| 26.75161 d | 79880 | 2.72 | 12.86 | 1 | threshold (1 transit with data) |
| 14.93083 d | 77970 | 2.52 | 12.41 | 3 | alias (single event: one transit carries 97% of the SNR²; odd/even depths differ by 7.9σ (2832 and 82099 ppm): an eclipsing binary at 29.8617 d?) |
| 19.86773 d | 45670 | 2.96 | 10.62 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 1, -5.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.6σ; odd/even depths differ by 7.6σ (11206 and 76451 ppm): an eclipsing binary at 39.7355 d?) |
| 17.8277 d | 32790 | 3.69 | 9.844 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 6.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-898 b subtracted; 64,571 points over 1459.45 d, white noise 594.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.076962 d | 293.1 | 0.332 | 5.951 | 0 |  (0 transits with data) |
| 3.839932 d | 176.8 | 0.601 | 5.416 | 0 |  (0 transits with data) |
| 3.442191 d | 230.7 | 0.284 | 5.192 | 0 |  (0 transits with data) |
| 1.606362 d | 132.6 | 0.38 | 5.088 | 0 |  (0 transits with data) |
| 3.497567 d | 125.8 | 0.917 | 5.074 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

