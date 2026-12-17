# Kepler-227

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26539443 | 4 | 2 min | 66,765 | 2460313 to 2460559 |
| Kepler | kplr010797460 | 17 | 29 min | 64,814 | 2454965 to 2456424 |

## Kepler-227 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 1.92) | — | — | — | — | — | — | — | not run |
| Kepler | 141 | folded (SNR 31.2) | — | 0.02321 +0.00051 −0.00060 | 88.41 +0.24 −0.24 | 0.575 +0.056 −0.070 | 20.54 +0.93 −0.96 | 2.979 +0.091 −0.061 | 539 +24 −27 | ok, 141 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.92; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 153 transits folded at one period: T0 2455696.16778 ± 0.00255, P 9.4880563 ± 0.0000575 d, 518 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-227 b folded, Kepler](figures/Kepler-227_b_kepler_fold.svg)

## Kepler-227 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.33) | — | — | — | — | — | — | — | not run |
| Kepler | 25 | folded (SNR 21.9) | — | 0.02876 +0.00078 −0.00077 | 89.37 +0.06 −0.06 | 0.728 +0.031 −0.040 | 65.75 +3.46 −3.04 | 4.604 +0.082 −0.084 | 827 +45 −44 | ok, 24 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.33; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 27 transits folded at one period: T0 2455702.95230 ± 0.00392, P 54.4184220 ± 0.000506 d, 700 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-227 c folded, Kepler](figures/Kepler-227_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-227 b, Kepler-227 c subtracted; 66,386 points over 246.343 d, white noise 30380 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 64.49139 d | 21860 | 2.3 | 7.213 | 2 | candidate (single event: one transit carries 73% of the SNR²) |
| 22.24255 d | 11660 | 1.89 | 5.98 | 6 | alias (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 0, 3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.9σ (4036 and 19275 ppm): an eclipsing binary at 44.4851 d?) |
| 0.6135074 d | 3095 | 1.03 | 5.933 | 154 | candidate |
| 3.477108 d | 3595 | 3.32 | 5.422 | 29 | candidate |
| 14.8346 d | 9748 | 2.22 | 5.347 | 6 | candidate (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 0, 3.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-227 b, Kepler-227 c subtracted; 64,601 points over 1459.45 d, white noise 414.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.90921 d | 226 | 1.19 | 6.464 | 32 | candidate |
| 48.07716 d | 241.2 | 2.65 | 6.289 | 29 | candidate (one transit deviates (epoch 20, 5.0σ; another planet's transit or a gap's edge?)) |
| 57.93798 d | 194.2 | 5.19 | 6.249 | 22 | unstable (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 16, 7.4σ; another planet's transit or a gap's edge?)) |
| 3.710863 d | 104.6 | 0.847 | 5.507 | 0 |  (0 transits with data) |
| 0.8986573 d | 83.93 | 0.316 | 5.389 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

