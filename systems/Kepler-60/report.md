# Kepler-60

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158923465 | 9 | 30 min, 10 min, 2 min | 85,101 | 2458683 to 2460559 |
| Kepler | kplr006768394 | 27 | 29 min, 59 s | 680,357 | 2454965 to 2456424 |

## Kepler-60 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 31 | not recovered (fold SNR 4.26) | — | — | — | — | — | — | — | not run |
| Kepler | 176 | folded (SNR 22.3) | — | 0.01056 +0.00039 −0.00038 | 88.58 +0.96 −0.94 | 0.267 +0.164 −0.180 | 10.69 +0.52 −0.44 | 4.915 +0.242 −0.271 | 111 +8 −8 | ok, 88 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.26; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 189 transits folded at one period: T0 2455696.55036 ± 0.0037, P 7.1329611 ± 0.0000626 d, 114 ppm in the fold.

Kepler fit: 88 of 176 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-60 b folded, Kepler](figures/Kepler-60_b_kepler_fold.svg)

## Kepler-60 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | not recovered (fold SNR 3.26) | — | — | — | — | — | — | — | not run |
| Kepler | 139 | folded (SNR 24.7) | — | 0.01275 +0.00051 −0.00053 | 87.13 +0.45 −0.41 | 0.631 +0.063 −0.084 | 12.56 +0.62 −0.58 | 4.295 +0.264 −0.219 | 163 +13 −13 | ok, 69 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.26; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 151 transits folded at one period: T0 2455695.51805 ± 0.0036, P 8.9190255 ± 0.0000762 d, 146 ppm in the fold.

Kepler fit: 69 of 138 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-60 c folded, Kepler](figures/Kepler-60_c_kepler_fold.svg)

## Kepler-60 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 2.63) | — | — | — | — | — | — | — | not run |
| Kepler | 106 | folded (SNR 13.8) | — | 0.01367 +0.00086 −0.00088 | 86.47 +0.19 −0.21 | 0.933 +0.010 −0.015 | 15.10 +0.69 −0.71 | 2.384 +0.149 −0.114 | 187 +24 −23 | ok, 106 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.63; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 115 transits folded at one period: T0 2455692.15509 ± 0.00198, P 11.8981731 ± 0.0000559 d, 124 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-60 d folded, Kepler](figures/Kepler-60_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-60 b, Kepler-60 c, Kepler-60 d subtracted; 84,651 points over 1875.84 d, white noise 7817 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 69.47345 d | 8297 | 3.47 | 6.478 | 2 | candidate (single event: one transit carries 57% of the SNR²) |
| 70.29518 d | 7755 | 3.45 | 6.306 | 3 | candidate |
| 89.32811 d | 8531 | 3.45 | 6.208 | 2 | alias (single event: one transit carries 62% of the SNR²) |
| 84.99255 d | 4827 | 2.48 | 5.86 | 4 | candidate |
| 5.522157 d | 1490 | 2.38 | 5.63 | 41 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-60 b, Kepler-60 c, Kepler-60 d subtracted; 678,165 points over 1459.46 d, white noise 183.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Listed: 67.75732 d (343.8 ppm, SNR 9.037, 8 transits); 75.27691 d (343.7 ppm, SNR 8.897, 6 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.75732 d | 343.8 | 0.855 | 9.037 | 8 | threshold (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 21, 22.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.0σ; odd/even depths differ by 7.2σ (616 and 87 ppm): an eclipsing binary at 135.5146 d?) |
| 75.27691 d | 343.7 | 0.913 | 8.897 | 6 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 19, 21.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.9σ; odd/even depths differ by 5.9σ (561 and 123 ppm): an eclipsing binary at 150.5538 d?) |
| 65.47124 d | 295.4 | 0.868 | 8.383 | 7 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 22, 22.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.8σ; odd/even depths differ by 5.1σ (110 and 468 ppm): an eclipsing binary at 130.9425 d?) |
| 41.8076 d | 239.5 | 0.884 | 8.27 | 12 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 34, 23.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.8σ; odd/even depths differ by 5.2σ (103 and 391 ppm): an eclipsing binary at 83.6152 d?) |
| 22.52955 d | 85.35 | 2.51 | 6.89 | 52 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 64, 17.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

