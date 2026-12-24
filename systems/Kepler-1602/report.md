# Kepler-1602

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138299395 | 8 | 2 min | 147,610 | 2459391 to 2460559 |
| Kepler | kplr005281113 | 14 | 29 min | 51,813 | 2454965 to 2456424 |

## Kepler-1602 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 3.46) | — | — | — | — | — | — | — | not run |
| Kepler | 94 | folded (SNR 11.9) | — | 0.00876 +0.00050 −0.00049 | 88.40 +0.39 −0.35 | 0.592 +0.099 −0.127 | 21.28 +1.24 −1.32 | 3.326 +0.184 −0.336 | 77 +9 −8 | ok, 92 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.46; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 107 transits folded at one period: T0 2455691.30199 ± 0.00272, P 11.1793464 ± 0.0000722 d, 74.3 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1602 b folded, Kepler](figures/Kepler-1602_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1602 b subtracted; 147,092 points over 1168.55 d, white noise 8346 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6. Listed: 96.53765 d (8441 ppm, SNR 10.54, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.2927 d | 10050 | 2.9 | 10.66 | 2 | candidate (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 10, 2.9σ; another planet's transit or a gap's edge?)) |
| 96.53765 d | 8441 | 4.06 | 10.54 | 2 | candidate (single event: one transit carries 59% of the SNR²; odd/even depths differ by 4.3σ (15361 and 6841 ppm): an eclipsing binary at 193.0753 d?) |
| 86.88666 d | 8395 | 1.75 | 9.872 | 3 | alias (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 10, 4.2σ; another planet's transit or a gap's edge?)) |
| 80.30345 d | 6283 | 4.81 | 9.673 | 2 | alias (single event: one transit carries 52% of the SNR²) |
| 91.54043 d | 10150 | 1.75 | 9.535 | 2 | candidate (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 10, 2.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1602 b subtracted; 51,630 points over 1459.45 d, white noise 125.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.479051 d | 48.75 | 1.58 | 5.946 | 104 | candidate |
| 14.52105 d | 26.51 | 6.93 | 5.765 | 74 | candidate (one transit deviates (epoch 53, -3.8σ; another planet's transit or a gap's edge?)) |
| 3.589257 d | 22.74 | 2.36 | 5.592 | 298 | candidate |
| 1.452167 d | 16.97 | 1.72 | 5.577 | 718 | candidate |
| 4.356477 d | 20.02 | 3.48 | 5.52 | 246 | alias (one transit deviates (epoch 155, 4.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)
