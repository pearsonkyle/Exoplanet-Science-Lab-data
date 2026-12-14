# Kepler-1253

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164557694 | 13 | 30 min, 2 min | 171,374 | 2458683 to 2460559 |
| Kepler | kplr010453588 | 18 | 29 min | 65,262 | 2454954 to 2456424 |

## Kepler-1253 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.59) | — | — | — | — | — | — | — | not run |
| Kepler | 21 | folded (SNR 15.2) | — | 0.01086 +0.00055 −0.00048 | 89.40 +0.19 −0.16 | 0.697 +0.084 −0.155 | 66.82 +9.99 −7.93 | 5.776 +0.283 −0.279 | 118 +12 −10 | ok, 20 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.59; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 21 transits folded at one period: T0 2455682.15702 ± 0.00491, P 68.8865153 ± 0.000796 d, 104 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1253 b folded, Kepler](figures/Kepler-1253_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1253 b subtracted; 170,614 points over 1875.82 d, white noise 3221 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.89523 d | 1801 | 6.08 | 8.628 | 2 | residue (single event: one transit carries 77% of the SNR²) |
| 94.45682 d | 1414 | 5.15 | 8.163 | 3 | alias (single event: one transit carries 69% of the SNR²) |
| 65.48298 d | 1254 | 5.15 | 7.435 | 3 | unstable (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 27, 3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.0σ (2175 and 765 ppm): an eclipsing binary at 130.9660 d?) |
| 63.60006 d | 1245 | 5.16 | 7.333 | 3 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 28, 3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.0σ (737 and 2175 ppm): an eclipsing binary at 127.2001 d?) |
| 96.98097 d | 1488 | 5.16 | 7.331 | 2 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 7, -2.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.4σ (805 and 2175 ppm): an eclipsing binary at 193.9619 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1253 b subtracted; 65,053 points over 1470.42 d, white noise 91.42 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 77.99357 d | 92.87 | 2.13 | 7.551 | 17 | threshold (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 16, 11.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.3σ (52 and 133 ppm): an eclipsing binary at 155.9871 d?) |
| 65.23783 d | 74.53 | 2.5 | 7.479 | 22 | unstable (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 19, 11.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ) |
| 46.17696 d | 69.63 | 1.97 | 7.157 | 30 | threshold (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 27, 12.5σ; another planet's transit or a gap's edge?)) |
| 33.72702 d | 57.75 | 1.92 | 6.847 | 41 | candidate (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 37, 12.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (84 and 30 ppm): an eclipsing binary at 67.4540 d?) |
| 55.39145 d | 68.34 | 2.27 | 6.777 | 25 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 22, 12.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

