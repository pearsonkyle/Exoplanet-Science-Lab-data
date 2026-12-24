# Kepler-1788

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159646433 | 5 | 2 min | 90,406 | 2459391 to 2460533 |
| Kepler | kplr009279354 | 17 | 29 min | 64,798 | 2454965 to 2456424 |

## Kepler-1788 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 46 | not recovered (fold SNR 3.01) | — | — | — | — | — | — | — | not run |
| Kepler | 478 | folded (SNR 33.4) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.01; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 516 transits folded at one period: T0 2455693.07766 ± 0.000859, P 2.8001115 ± 0.00000571 d, 562 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1788 b subtracted; 90,063 points over 1142.48 d, white noise 28760 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 5.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 63.70206 d | 19220 | 3.56 | 8.533 | 2 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 0, 2.6σ; another planet's transit or a gap's edge?)) |
| 47.77655 d | 19220 | 3.56 | 8.533 | 2 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 0, 2.6σ; another planet's transit or a gap's edge?)) |
| 54.60177 d | 19180 | 3.56 | 8.515 | 2 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 0, 2.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (11620 and 27960 ppm): an eclipsing binary at 109.2035 d?) |
| 76.44247 d | 19170 | 3.56 | 8.51 | 2 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 0, 2.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (11620 and 27960 ppm): an eclipsing binary at 152.8849 d?) |
| 74.86938 d | 13980 | 3.57 | 8.289 | 3 | candidate (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 0, 4.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.9σ; odd/even depths differ by 4.9σ (9036 and 27955 ppm): an eclipsing binary at 149.7388 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1788 b subtracted; 64,570 points over 1459.45 d, white noise 421.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.62. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.53876 d | 466.8 | 3.31 | 9.148 | 14 | threshold (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 10, 13.1σ; another planet's transit or a gap's edge?)) |
| 79.90333 d | 426.3 | 3.68 | 8.645 | 14 | candidate (single event: one transit carries 80% of the SNR²; inconsistent depths: χ²/dof 17.9; odd/even depths differ by 4.1σ; odd/even depths differ by 4.0σ (231 and 619 ppm): an eclipsing binary at 159.8067 d?) |
| 94.60751 d | 415.1 | 3.35 | 8.234 | 14 | candidate (single event: one transit carries 76% of the SNR²; inconsistent depths: χ²/dof 18.9; odd/even depths differ by 4.2σ; odd/even depths differ by 4.1σ (202 and 619 ppm): an eclipsing binary at 189.2150 d?) |
| 82.45642 d | 558.9 | 1.72 | 8.193 | 16 | threshold (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 12, 11.9σ; another planet's transit or a gap's edge?)) |
| 49.26691 d | 248 | 4.54 | 8.079 | 27 | alias (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 20, 13.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.4σ (155 and 362 ppm): an eclipsing binary at 98.5338 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)
