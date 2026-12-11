# Kepler-1022

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159051188 | 3 | 2 min | 46,152 | 2460480 to 2460559 |
| Kepler | kplr010005788 | 17 | 29 min | 64,791 | 2454965 to 2456424 |

## Kepler-1022 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.94) | — | — | — | — | — | — | — | not run |
| Kepler | 125 | folded (SNR 31.9) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.94; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 133 transits folded at one period: T0 2455696.00825 ± 0.00132, P 10.9947010 ± 0.0000343 d, 765 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1022 b subtracted; 45,882 points over 79.3181 d, white noise 20860 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.0841 d | 14890 | 0.675 | 6.343 | 6 | alias (single event: one transit carries 60% of the SNR²) |
| 18.36746 d | 14240 | 0.993 | 6.064 | 4 | candidate (single event: one transit carries 79% of the SNR²) |
| 19.49625 d | 12690 | 1.1 | 5.867 | 4 | candidate (single event: one transit carries 79% of the SNR²) |
| 6.494025 d | 9876 | 0.732 | 5.671 | 10 | alias (single event: one transit carries 56% of the SNR²) |
| 4.349073 d | 8977 | 0.511 | 5.351 | 15 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1022 b subtracted; 64,572 points over 1459.45 d, white noise 404.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.21 d | 291.9 | 4.46 | 6.718 | 13 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 5, 9.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.3σ (460 and 170 ppm): an eclipsing binary at 176.4200 d?) |
| 58.61791 d | 277.9 | 2.92 | 6.666 | 22 | alias (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 8, 8.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 3.9σ (101 and 429 ppm): an eclipsing binary at 117.2358 d?) |
| 56.54025 d | 230.6 | 4.18 | 6.433 | 20 | candidate (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 8, 9.8σ; another planet's transit or a gap's edge?)) |
| 2.61614 d | 123 | 0.477 | 5.958 | 0 |  (0 transits with data) |
| 7.089167 d | 94 | 2.09 | 5.716 | 189 | candidate (one transit deviates (epoch 70, 8.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

