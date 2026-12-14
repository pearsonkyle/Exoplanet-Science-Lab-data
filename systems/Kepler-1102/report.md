# Kepler-1102

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 47976987 | 5 | 2 min | 79,065 | 2460313 to 2460559 |
| Kepler | kplr010709622 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1102 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.95) | — | — | — | — | — | — | — | not run |
| Kepler | 27 | folded (SNR 16) | — | 0.01837 +0.00061 −0.00065 | 89.85 +0.11 −0.16 | 0.133 +0.132 −0.095 | 49.03 +2.29 −3.04 | 8.011 +0.539 −0.389 | 338 +23 −24 | ok, 27 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.95; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 28 transits folded at one period: T0 2455677.93129 ± 0.00639, P 51.3304315 ± 0.000779 d, 359 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1102 b folded, Kepler](figures/Kepler-1102_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1102 b subtracted; 78,591 points over 246.346 d, white noise 22650 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 5.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 31.39362 d | 12020 | 8.3 | 9.307 | 2 | alias (single event: one transit carries 96% of the SNR²) |
| 39.11014 d | 9095 | 8.51 | 8.676 | 3 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 0, -3.0σ; another planet's transit or a gap's edge?)) |
| 31.91444 d | 9303 | 5.96 | 8.367 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, -3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.8σ (12232 and 2973 ppm): an eclipsing binary at 63.8289 d?) |
| 38.39789 d | 8136 | 5.84 | 8.213 | 3 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 5, -3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.7σ (2038 and 10362 ppm): an eclipsing binary at 76.7958 d?) |
| 37.92077 d | 8612 | 5.81 | 8.049 | 3 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 5, -3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.1σ (2340 and 11728 ppm): an eclipsing binary at 75.8415 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1102 b subtracted; 64,571 points over 1459.45 d, white noise 396.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.98659 d | 225.6 | 1.28 | 5.592 | 27 | candidate |
| 1.234451 d | 46.74 | 1.14 | 5.259 | 342 | candidate |
| 13.45254 d | 143 | 1.37 | 5.247 | 75 | candidate |
| 21.40236 d | 121.8 | 2.81 | 5.158 | 63 | candidate |
| 3.300935 d | 92.22 | 0.7 | 4.957 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

