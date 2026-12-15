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

**TESS:** Kepler-1602 b subtracted; 147,078 points over 1168.55 d, white noise 8374 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.98. Listed: 96.53772 d (8424 ppm, SNR 10.28, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.29277 d | 10020 | 2.9 | 10.56 | 2 | candidate (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 10, 2.9σ; another planet's transit or a gap's edge?)) |
| 96.53772 d | 8424 | 4.06 | 10.28 | 2 | candidate (single event: one transit carries 59% of the SNR²; odd/even depths differ by 4.3σ (15696 and 6842 ppm): an eclipsing binary at 193.0754 d?) |
| 86.88673 d | 8356 | 1.75 | 9.895 | 3 | alias (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 10, 4.2σ; another planet's transit or a gap's edge?)) |
| 91.5405 d | 10120 | 1.75 | 9.568 | 2 | candidate (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 10, 3.0σ; another planet's transit or a gap's edge?)) |
| 66.83595 d | 9026 | 1.33 | 9.416 | 3 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 5, -4.5σ; another planet's transit or a gap's edge?)) |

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

