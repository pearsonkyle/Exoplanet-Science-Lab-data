# Kepler-1002

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 275494505 | 10 | 30 min, 2 min | 150,981 | 2458683 to 2460559 |
| Kepler | kplr007449136 | 29 | 29 min, 59 s | 850,450 | 2454954 to 2456424 |

## Kepler-1002 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 60 | not recovered (fold SNR 4.29) | — | — | — | — | — | — | — | not run |
| Kepler | 261 | folded (SNR 40) | — | 0.00927 +0.00024 −0.00023 | 88.24 +1.10 −0.97 | 0.234 +0.121 −0.145 | 7.63 +0.20 −0.22 | 4.254 +0.099 −0.113 | 86 +4 −4 | ok, 92 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.29; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 293 transits folded at one period: T0 2455686.70067 ± 0.00347, P 4.3364138 ± 0.0000355 d, 93 ppm in the fold.

Kepler fit: 92 of 274 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

![Kepler-1002 b folded, Kepler](figures/Kepler-1002_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1002 b subtracted; 150,419 points over 1875.84 d, white noise 2360 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.41666 d | 1761 | 8.46 | 6.562 | 2 | candidate (single event: one transit carries 53% of the SNR²) |
| 66.8495 d | 1286 | 2.2 | 6.438 | 4 | candidate |
| 92.70511 d | 1725 | 2.39 | 6.214 | 2 | candidate (single event: one transit carries 62% of the SNR²) |
| 99.40056 d | 1468 | 3.35 | 6.189 | 2 | candidate (single event: one transit carries 60% of the SNR²) |
| 86.56869 d | 1357 | 2.83 | 6.163 | 2 | alias (single event: one transit carries 59% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1002 b subtracted; 846,693 points over 1470.43 d, white noise 267.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.62. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 78.77243 d | 496 | 0.904 | 24.92 | 7 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 18, 57.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 28.3σ; odd/even depths differ by 22.0σ (63 and 919 ppm): an eclipsing binary at 157.5449 d?) |
| 95.6138 d | 459.1 | 0.82 | 23.42 | 7 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 15, 59.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 23.2σ; odd/even depths differ by 18.5σ (794 and 58 ppm): an eclipsing binary at 191.2276 d?) |
| 70.17211 d | 366.4 | 0.87 | 22.14 | 9 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 20, 60.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 19.7σ; odd/even depths differ by 14.5σ (73 and 565 ppm): an eclipsing binary at 140.3442 d?) |
| 52.15203 d | 296.1 | 0.855 | 20.67 | 11 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 28, 62.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 23.0σ; odd/even depths differ by 16.0σ (82 and 542 ppm): an eclipsing binary at 104.3041 d?) |
| 55.46086 d | 289.8 | 0.872 | 20.43 | 10 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 26, 61.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 21.9σ; odd/even depths differ by 14.4σ (80 and 491 ppm): an eclipsing binary at 110.9217 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

