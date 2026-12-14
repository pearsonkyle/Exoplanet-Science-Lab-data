# Kepler-1406

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137483383 | 8 | 30 min, 10 min, 2 min | 84,121 | 2458683 to 2460559 |
| Kepler | kplr003852655 | 18 | 29 min | 65,265 | 2454954 to 2456424 |

## Kepler-1406 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 1.8) | — | — | — | — | — | — | — | not run |
| Kepler | 119 | folded (SNR 12.3) | — | 0.00932 +0.00045 −0.00048 | 87.73 +0.49 −0.44 | 0.790 +0.051 −0.084 | 19.99 +2.81 −2.26 | 2.794 +0.115 −0.095 | 87 +9 −9 | ok, 115 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.8; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 126 transits folded at one period: T0 2455686.82014 ± 0.00253, P 11.6290143 ± 0.0000694 d, 72.8 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1406 b folded, Kepler](figures/Kepler-1406_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1406 b subtracted; 83,695 points over 1875.84 d, white noise 6617 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 25.1. Listed: 99.36903 d (73930 ppm, SNR 35.74, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.36903 d | 73930 | 1.78 | 35.74 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 34.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 42.6σ; odd/even depths differ by 42.6σ (8217 and 192415 ppm): an eclipsing binary at 198.7381 d?) |
| 67.09032 d | 54160 | 2.95 | 34.89 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 38.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 46.3σ; odd/even depths differ by 46.4σ (5646 and 160799 ppm): an eclipsing binary at 134.1806 d?) |
| 82.0059 d | 52490 | 2.96 | 33.82 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 39.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 47.3σ; odd/even depths differ by 46.5σ (5640 and 160827 ppm): an eclipsing binary at 164.0118 d?) |
| 90.05133 d | 50450 | 2.96 | 33.45 | 3 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 39.6σ; another planet's transit or a gap's edge?)) |
| 44.54964 d | 47890 | 2.95 | 33.14 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 40.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 47.8σ; odd/even depths differ by 47.7σ (6087 and 160989 ppm): an eclipsing binary at 89.0993 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1406 b subtracted; 65,063 points over 1470.42 d, white noise 139.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.66408 d | 107 | 2.36 | 6.134 | 16 | candidate |
| 20.18674 d | 52.29 | 2.33 | 5.99 | 68 | candidate |
| 8.830682 d | 34.3 | 2.25 | 5.844 | 154 | candidate |
| 9.054212 d | 34.83 | 2.09 | 5.617 | 147 | candidate |
| 8.485211 d | 38.59 | 1.48 | 5.407 | 149 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

