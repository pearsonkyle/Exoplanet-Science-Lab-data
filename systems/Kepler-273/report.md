# Kepler-273

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159726559 | 3 | 2 min | 46,627 | 2460480 to 2460559 |
| Kepler | kplr010468940 | 17 | 29 min | 64,814 | 2454965 to 2456424 |

## Kepler-273 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | not recovered (fold SNR 2.86) | — | — | — | — | — | — | — | not run |
| Kepler | 450 | folded (SNR 31.5) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.86; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 491 transits folded at one period: T0 2455694.04054 ± 0.00152, P 2.9365251 ± 0.0000106 d, 293 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Kepler-273 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 4.02) | — | — | — | — | — | — | — | not run |
| Kepler | 167 | folded (SNR 24.3) | — | 0.01662 +0.00043 −0.00041 | 89.53 +0.33 −0.39 | 0.167 +0.137 −0.116 | 20.36 +0.58 −0.58 | 2.993 +0.090 −0.084 | 276 +15 −13 | ok, 165 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.02; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 181 transits folded at one period: T0 2455697.19506 ± 0.00251, P 8.0150855 ± 0.0000478 d, 289 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-273 c folded, Kepler](figures/Kepler-273_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-273 b, Kepler-273 c subtracted; 46,365 points over 79.3183 d, white noise 17490 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.11. Listed: 25.91602 d (25830 ppm, SNR 8.19, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.91602 d | 25830 | 5.12 | 8.19 | 2 | threshold (single event: one transit carries 86% of the SNR²) |
| 38.62941 d | 26290 | 5.53 | 7.803 | 2 | alias (single event: one transit carries 97% of the SNR²; odd/even depths differ by 5.3σ (3971 and 25559 ppm): an eclipsing binary at 77.2588 d?) |
| 28.82227 d | 15570 | 1.17 | 7.107 | 3 | alias (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 0, 3.0σ; another planet's transit or a gap's edge?)) |
| 14.41129 d | 13520 | 1.14 | 6.813 | 4 | alias (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 0, 3.5σ; another planet's transit or a gap's edge?)) |
| 17.4249 d | 9829 | 1.53 | 6.087 | 4 | alias (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 0, 4.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-273 b, Kepler-273 c subtracted; 64,622 points over 1459.45 d, white noise 328.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.8034 d | 267.7 | 4.97 | 6.878 | 10 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 8, 10.2σ; another planet's transit or a gap's edge?)) |
| 89.18931 d | 238.1 | 3.94 | 6.757 | 14 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 9, 10.1σ; another planet's transit or a gap's edge?)) |
| 90.46618 d | 254.1 | 3.39 | 6.749 | 14 | candidate (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 9, 9.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.4σ (388 and 135 ppm): an eclipsing binary at 180.9324 d?) |
| 55.27446 d | 201.6 | 2.59 | 6.046 | 23 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 15, 9.9σ; another planet's transit or a gap's edge?)) |
| 1.701051 d | 96.33 | 0.259 | 5.355 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

