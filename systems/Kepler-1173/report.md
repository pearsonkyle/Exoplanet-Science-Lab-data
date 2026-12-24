# Kepler-1173

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 275490034 | 9 | 30 min, 2 min | 129,713 | 2458683 to 2460559 |
| Kepler | kplr009221517 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1173 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 295 | not recovered (fold SNR 1.96) | — | — | — | — | — | — | — | not run |
| Kepler | 1715 | folded (SNR 27.5) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.96; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1856 transits folded at one period: T0 2455694.57320 ± 0.000803, P 0.7698520 ± 0.00000147 d, 96.5 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1173 b subtracted; 129,198 points over 1875.84 d, white noise 7419 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.47885 d | 4841 | 4.55 | 7.102 | 2 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 0, 9.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.6σ; odd/even depths differ by 9.6σ (2630 and 23838 ppm): an eclipsing binary at 188.9577 d?) |
| 65.89095 d | 5617 | 1.81 | 6.866 | 3 | candidate (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 0, 5.0σ; another planet's transit or a gap's edge?)) |
| 66.55689 d | 8007 | 1.52 | 6.547 | 2 | candidate (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 0, 7.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.2σ; odd/even depths differ by 8.2σ (4339 and 35297 ppm): an eclipsing binary at 133.1138 d?) |
| 84.73614 d | 5079 | 2.97 | 6.493 | 2 | candidate (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 0, 8.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.9σ; odd/even depths differ by 9.2σ (2812 and 28059 ppm): an eclipsing binary at 169.4723 d?) |
| 1.922614 d | 447.2 | 2.82 | 4.798 | 122 | alias (inconsistent depths: χ²/dof 2.8) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1173 b subtracted; 64,592 points over 1459.45 d, white noise 170.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 90.01535 d | 128.2 | 3.82 | 6.357 | 13 | alias (inconsistent depths: χ²/dof 4.0) |
| 14.41581 d | 85.35 | 1.03 | 5.997 | 11 | candidate |
| 4.788279 d | 30.7 | 2.46 | 5.579 | 274 | candidate |
| 3.425026 d | 29.32 | 1.71 | 5.264 | 382 | candidate |
| 1.018717 d | 20.72 | 0.936 | 5.111 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)
