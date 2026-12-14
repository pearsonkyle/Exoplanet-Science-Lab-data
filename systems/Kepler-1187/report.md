# Kepler-1187

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121021644 | 2 | 2 min | 34,254 | 2460480 to 2460533 |
| Kepler | kplr003219995 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1187 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.53) | — | — | — | — | — | — | — | not run |
| Kepler | 70 | folded (SNR 28.3) | — | 0.02406 +0.00075 −0.00089 | 88.42 +0.39 −0.31 | 0.788 +0.050 −0.096 | 28.49 +4.76 −3.20 | 3.318 +0.068 −0.063 | 579 +36 −42 | ok, 68 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.53; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 77 transits folded at one period: T0 2455694.03817 ± 0.00282, P 18.8706070 ± 0.000126 d, 468 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1187 b folded, Kepler](figures/Kepler-1187_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1187 b subtracted; 33,989 points over 53.2488 d, white noise 22350 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 6.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 23.72636 d | 68860 | 9.29 | 21.76 | 1 |  (1 transit with data; odd/even depths differ by 17.3σ (69486 and -2501 ppm): an eclipsing binary at 47.4527 d?) |
| 22.66106 d | 91240 | 7.96 | 20.95 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, -4.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 15.8σ (97343 and 7424 ppm): an eclipsing binary at 45.3221 d?) |
| 20.11317 d | 75920 | 2.39 | 20.5 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 2, -6.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.6σ; odd/even depths differ by 6.6σ (86852 and 13700 ppm): an eclipsing binary at 40.2263 d?) |
| 15.84928 d | 68850 | 2.82 | 19.3 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 2, -7.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.6σ; odd/even depths differ by 11.6σ (85511 and 7350 ppm): an eclipsing binary at 31.6986 d?) |
| 7.026512 d | 30170 | 1.97 | 17.28 | 7 | candidate (single event: one transit carries 66% of the SNR²; inconsistent depths: χ²/dof 72.4; odd/even depths differ by 5.8σ; odd/even depths differ by 5.9σ (43060 and 22008 ppm): an eclipsing binary at 14.0530 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1187 b subtracted; 64,588 points over 1459.45 d, white noise 305.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.82121 d | 338.4 | 1.86 | 6.565 | 13 | candidate (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 10, 7.0σ; another planet's transit or a gap's edge?)) |
| 7.756786 d | 149.9 | 0.544 | 5.825 | 0 |  (0 transits with data) |
| 6.962362 d | 85.44 | 1.46 | 5.744 | 177 | candidate |
| 7.06943 d | 70.78 | 2.03 | 5.556 | 191 | candidate (one transit deviates (epoch 140, 8.5σ; another planet's transit or a gap's edge?)) |
| 9.992319 d | 76.48 | 2.27 | 5.412 | 135 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

