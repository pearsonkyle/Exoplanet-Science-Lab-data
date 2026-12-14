# Kepler-1163

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 406950324 | 13 | 30 min, 2 min, 3 min | 176,600 | 2458683 to 2460559 |
| Kepler | kplr011811193 | 18 | 29 min | 65,266 | 2454954 to 2456424 |

## Kepler-1163 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 52 | not recovered (fold SNR 2.51) | — | — | — | — | — | — | — | not run |
| Kepler | 220 | folded (SNR 22.4) | — | 0.00705 +0.00030 −0.00024 | 87.79 +1.34 −1.42 | 0.457 +0.187 −0.256 | 11.77 +1.07 −1.61 | 3.564 +0.125 −0.109 | 50 +4 −3 | ok, 219 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.51; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 240 transits folded at one period: T0 2455688.52500 ± 0.00308, P 6.1178403 ± 0.0000444 d, 48.4 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1163 b folded, Kepler](figures/Kepler-1163_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1163 b subtracted; 175,770 points over 1875.84 d, white noise 3356 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.94. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.25835 d | 1059 | 5.03 | 7.953 | 6 | candidate (odd/even depths differ by 3.4σ; odd/even depths differ by 3.2σ (1488 and 624 ppm): an eclipsing binary at 140.5167 d?) |
| 77.03366 d | 1834 | 2.81 | 7.472 | 5 | candidate (single event: one transit carries 55% of the SNR²) |
| 86.12123 d | 1477 | 4.26 | 7.461 | 4 | candidate (one transit deviates (epoch 13, -3.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.2σ (998 and 2300 ppm): an eclipsing binary at 172.2425 d?) |
| 63.03424 d | 788.9 | 7.71 | 7.172 | 6 | alias (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 11, 3.8σ; another planet's transit or a gap's edge?)) |
| 98.7133 d | 1358 | 4.64 | 7.143 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1163 b subtracted; 65,051 points over 1470.42 d, white noise 73.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.31594 d | 37.17 | 7.34 | 6.855 | 17 | alias (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 5, 8.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.0σ; odd/even depths differ by 4.9σ (67 and 14 ppm): an eclipsing binary at 172.6319 d?) |
| 50.77287 d | 40.31 | 3.24 | 6.492 | 28 | alias (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 9, 10.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.2σ (63 and 23 ppm): an eclipsing binary at 101.5457 d?) |
| 76.16005 d | 30.22 | 7.65 | 6.291 | 19 | alias (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 6, 7.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.8σ (11 and 48 ppm): an eclipsing binary at 152.3201 d?) |
| 3.948642 d | 23.55 | 0.701 | 6.122 | 0 |  (0 transits with data) |
| 2.577901 d | 14.43 | 1.14 | 5.879 | 167 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

