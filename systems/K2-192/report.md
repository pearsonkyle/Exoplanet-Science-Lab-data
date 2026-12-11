# K2-192

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 187273811 | 1 | 2 min | 11,432 | 2460775 to 2460799 |
| K2 | ktwo212555594 | 1 | 29 min | 3,410 | 2457217 to 2457296 |

## K2-192 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.36) | — | — | — | — | — | — | — | not run |
| K2 | 18 | folded (SNR 8.67) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.36; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 19 transits folded at one period: T0 2457257.91343 ± 0.0014, P 4.1641758 ± 0.000299 d, 292 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-192 b subtracted; 11,354 points over 23.6944 d, white noise 3159 ppm; periods 0.5 to 10.513 d; the periodogram's noise floor is SNR 3.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.004777 d | 3778 | 0.656 | 6.56 | 2 | candidate (single event: one transit carries 76% of the SNR²) |
| 3.923669 d | 2048 | 0.709 | 5.911 | 5 | unstable (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 1, 2.8σ; another planet's transit or a gap's edge?)) |
| 9.173872 d | 1921 | 1.25 | 5.673 | 3 | candidate (single event: one transit carries 62% of the SNR²) |
| 2.613175 d | 1783 | 0.609 | 5.643 | 7 | alias (single event: one transit carries 54% of the SNR²; one transit deviates (epoch 2, 3.5σ; another planet's transit or a gap's edge?)) |
| 1.307756 d | 1052 | 0.885 | 5.489 | 13 | candidate (one transit deviates (epoch 4, 4.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-192 b subtracted; 3,329 points over 78.3152 d, white noise 93.55 ppm; periods 0.5 to 39.158 d; the periodogram's noise floor is SNR 4.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.17897 d | 1487 | 3.28 | 13.43 | 1 |  (1 transit with data) |
| 31.03989 d | 1520 | 2.43 | 13.29 | 1 |  (1 transit with data) |
| 26.48105 d | 757.3 | 3.99 | 11.7 | 3 | candidate (single event: one transit carries 59% of the SNR²; odd/even depths differ by 3.2σ) |
| 21.77576 d | 818 | 2.91 | 11.63 | 2 | threshold (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 2, -4.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.7σ; odd/even depths differ by 4.0σ (1058 and 489 ppm): an eclipsing binary at 43.5515 d?) |
| 13.70086 d | 518.3 | 2.38 | 10.08 | 6 | alias (single event: one transit carries 66% of the SNR²; inconsistent depths: χ²/dof 34.1; odd/even depths differ by 9.4σ; odd/even depths differ by 9.2σ (969 and 9 ppm): an eclipsing binary at 27.4017 d?) |

![Periodogram, K2](figures/residual_k2.svg)

