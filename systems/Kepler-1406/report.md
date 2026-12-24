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

**TESS:** Kepler-1406 b subtracted; 83,706 points over 1875.84 d, white noise 6617 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 25.2. Listed: 99.36903 d (74020 ppm, SNR 36.56, 2 transits); 98.84056 d (44970 ppm, SNR 30.55, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.36903 d | 74020 | 1.78 | 36.56 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 34.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 43.5σ; odd/even depths differ by 43.6σ (8221 and 192414 ppm): an eclipsing binary at 198.7381 d?) |
| 67.09032 d | 54190 | 2.95 | 35.09 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 38.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 46.6σ; odd/even depths differ by 46.7σ (5646 and 160799 ppm): an eclipsing binary at 134.1806 d?) |
| 84.21431 d | 55160 | 2.95 | 34.56 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 38.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 47.1σ; odd/even depths differ by 46.8σ (2676 and 161039 ppm): an eclipsing binary at 168.4286 d?) |
| 82.0059 d | 52510 | 2.96 | 34.01 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 39.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 47.5σ; odd/even depths differ by 46.7σ (5641 and 160824 ppm): an eclipsing binary at 164.0118 d?) |
| 68.61529 d | 54090 | 2.94 | 33.88 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 38.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 17.1σ (9650 and 54105 ppm): an eclipsing binary at 137.2306 d?; odd/even transits offset by -51.8 min (4.4σ): an eccentric eclipsing binary at 137.2306 d?) |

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
