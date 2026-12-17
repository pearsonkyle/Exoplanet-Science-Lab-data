# Kepler-1953

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158625687 | 2 | 2 min | 29,770 | 2460480 to 2460559 |
| Kepler | kplr009702006 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1953 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.75) | — | — | — | — | — | — | — | not run |
| Kepler | 212 | folded (SNR 10.1) | — | 0.01291 +0.00070 −0.00071 | 89.14 +0.57 −0.56 | 0.271 +0.171 −0.177 | 18.20 +0.77 −0.82 | 2.537 +0.117 −0.131 | 167 +19 −18 | ok, 158 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.75; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 231 transits folded at one period: T0 2455694.65883 ± 0.00257, P 6.2456879 ± 0.0000381 d, 156 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1953 b folded, Kepler](figures/Kepler-1953_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1953 b subtracted; 29,611 points over 79.318 d, white noise 32720 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 3.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.682311 d | 13030 | 0.584 | 5.729 | 11 | candidate |
| 1.623479 d | 5714 | 1.29 | 5.466 | 24 | candidate |
| 3.319402 d | 13520 | 0.363 | 5.317 | 14 | candidate |
| 7.364111 d | 16930 | 0.696 | 5.262 | 5 | alias (single event: one transit carries 52% of the SNR²) |
| 1.227074 d | 5455 | 0.873 | 5.209 | 34 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1953 b subtracted; 64,589 points over 1459.45 d, white noise 440.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 69.55189 d | 447.6 | 1.91 | 7.368 | 17 | threshold (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 12, 6.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (219 and 644 ppm): an eclipsing binary at 139.1038 d?) |
| 13.88063 d | 236.4 | 1.21 | 7.055 | 40 | candidate |
| 34.9924 d | 351 | 1.24 | 6.854 | 18 | candidate (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 24, 7.9σ; another planet's transit or a gap's edge?)) |
| 9.350881 d | 128.6 | 1.95 | 6.133 | 143 | alias |
| 3.111647 d | 124.5 | 0.601 | 5.702 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

