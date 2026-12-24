# Kepler-1129

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137212833 | 4 | 2 min | 73,845 | 2460313 to 2460559 |
| Kepler | kplr006041734 | 14 | 29 min | 54,970 | 2455185 to 2456424 |

## Kepler-1129 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.5) | — | — | — | — | — | — | — | not run |
| Kepler | 48 | folded (SNR 21.4) | — | 0.02715 +0.00134 −0.00130 | 88.71 +0.27 −0.29 | 0.792 +0.057 −0.083 | 35.26 +5.10 −4.36 | 3.442 +0.114 −0.103 | 737 +74 −69 | ok, 48 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.5; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 51 transits folded at one period: T0 2455796.61110 ± 0.00263, P 24.3397108 ± 0.000179 d, 598 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1129 b folded, Kepler](figures/Kepler-1129_b_kepler_fold.svg)

## Kepler-1129 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.8) | — | — | — | — | — | — | — | not run |
| Kepler | 16 | folded (SNR 12.8) | — | 0.02368 +0.00127 −0.00139 | 89.47 +0.14 −0.15 | 0.731 +0.081 −0.122 | 78.33 +12.00 −10.45 | 5.351 +0.208 −0.236 | 561 +62 −64 | ok, 16 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.8; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 16 transits folded at one period: T0 2455839.07068 ± 0.00434, P 76.5355954 ± 0.000928 d, 482 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1129 c folded, Kepler](figures/Kepler-1129_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1129 b, Kepler-1129 c subtracted; 73,517 points over 246.346 d, white noise 46870 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.3. Listed: 65.8958 d (69580 ppm, SNR 8.372, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 65.8958 d | 69580 | 0.674 | 8.372 | 2 | candidate (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 3, 2.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.8σ (107807 and 43053 ppm): an eclipsing binary at 131.7916 d?) |
| 49.43017 d | 40690 | 1.76 | 7.858 | 2 | alias (single event: one transit carries 73% of the SNR²) |
| 15.20829 d | 21360 | 1.36 | 7.097 | 8 | alias (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 15, 5.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ) |
| 15.68832 d | 24850 | 1.34 | 7.036 | 6 | candidate (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 14, 4.8σ; another planet's transit or a gap's edge?)) |
| 25.69953 d | 45630 | 0.558 | 6.934 | 4 | alias (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 8, 5.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.6σ (24518 and 71399 ppm): an eclipsing binary at 51.3991 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1129 b, Kepler-1129 c subtracted; 54,765 points over 1238.54 d, white noise 403.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.97629 d | 325.8 | 5.96 | 7.681 | 11 | candidate (inconsistent depths: χ²/dof 6.4; odd/even transits offset by 176.2 min (6.4σ): an eccentric eclipsing binary at 185.9526 d?) |
| 89.69048 d | 276.1 | 6.39 | 7.512 | 13 | candidate (inconsistent depths: χ²/dof 11.1) |
| 5.386347 d | 60.27 | 6.26 | 6.485 | 207 | candidate (one transit deviates (epoch 212, 4.4σ; another planet's transit or a gap's edge?)) |
| 16.40526 d | 118.8 | 5.01 | 6.417 | 66 | candidate (one transit deviates (epoch 44, 6.9σ; another planet's transit or a gap's edge?)) |
| 10.75298 d | 79.94 | 6.59 | 6.3 | 105 | candidate (one transit deviates (epoch 106, 4.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)
