# Kepler-1614

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48451562 | 3 | 2 min | 45,812 | 2460340 to 2460559 |
| Kepler | kplr011650401 | 14 | 29 min | 51,503 | 2454965 to 2456424 |

## Kepler-1614 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 1.84) | — | — | — | — | — | — | — | not run |
| Kepler | 266 | folded (SNR 9.57) | — | 0.01539 +0.00076 −0.00075 | 88.67 +0.90 −1.05 | 0.246 +0.179 −0.167 | 10.51 +0.45 −0.51 | 2.801 +0.123 −0.146 | 237 +24 −23 | ok, 262 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.84; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 289 transits folded at one period: T0 2455695.36735 ± 0.00292, P 3.9466091 ± 0.0000273 d, 222 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1614 b folded, Kepler](figures/Kepler-1614_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1614 b subtracted; 45,535 points over 219.425 d, white noise 54360 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 4.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.93449 d | 43420 | 3.61 | 10.93 | 2 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 5, 4.1σ; another planet's transit or a gap's edge?)) |
| 26.72373 d | 47620 | 2.49 | 9.193 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 5, 4.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.2σ; odd/even depths differ by 6.3σ (80884 and 16083 ppm): an eclipsing binary at 53.4475 d?) |
| 19.29445 d | 32490 | 3.14 | 9.118 | 3 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 7, 5.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.7σ; odd/even depths differ by 6.9σ (70812 and 17115 ppm): an eclipsing binary at 38.5889 d?) |
| 33.21552 d | 36110 | 3.48 | 8.478 | 3 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 4, 5.4σ; another planet's transit or a gap's edge?)) |
| 22.15022 d | 35870 | 3.3 | 8.442 | 3 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 6, 5.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1614 b subtracted; 51,360 points over 1459.45 d, white noise 799.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.1633 d | 356 | 0.752 | 5.676 | 0 |  (0 transits with data) |
| 3.586846 d | 240.6 | 0.621 | 5.269 | 0 |  (0 transits with data) |
| 2.413316 d | 218 | 0.501 | 5.218 | 0 |  (0 transits with data) |
| 1.707123 d | 148.9 | 0.703 | 5.038 | 0 |  (0 transits with data) |
| 1.314069 d | 199.7 | 0.3 | 5.035 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

