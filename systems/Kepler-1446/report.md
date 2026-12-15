# Kepler-1446

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159050852 | 11 | 30 min, 2 min | 152,689 | 2458683 to 2460559 |
| Kepler | kplr009885417 | 18 | 29 min | 65,260 | 2454954 to 2456424 |

## Kepler-1446 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 377 | not recovered (fold SNR 2.81) | — | — | — | — | — | — | — | not run |
| Kepler | 1946 | folded (SNR 54.2) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.81; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 2081 transits folded at one period: T0 2455689.10013 ± 0.000995, P 0.6899683 ± 0.00000162 d, 98.7 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1446 b subtracted; 151,985 points over 1875.84 d, white noise 2896 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.16829 d | 7272 | 1.48 | 18.22 | 2 | threshold (single event: one transit carries 53% of the SNR²) |
| 88.22438 d | 4800 | 1.48 | 15.1 | 3 | alias (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 8, -8.2σ; another planet's transit or a gap's edge?)) |
| 75.62011 d | 4714 | 1.48 | 14.96 | 3 | alias (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 24, -8.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.2σ; odd/even depths differ by 6.4σ (7961 and 3471 ppm): an eclipsing binary at 151.2402 d?) |
| 44.11275 d | 3764 | 1.6 | 14.65 | 4 | alias (single event: one transit carries 50% of the SNR²; inconsistent depths: χ²/dof 41.9; odd/even depths differ by 4.8σ; odd/even depths differ by 4.8σ (1877 and 4576 ppm): an eclipsing binary at 88.2255 d?) |
| 76.94443 d | 4096 | 1.57 | 13.6 | 3 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 21, 5.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.5σ; odd/even depths differ by 6.9σ (7306 and 2761 ppm): an eclipsing binary at 153.8889 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1446 b subtracted; 64,985 points over 1470.42 d, white noise 83.54 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7146315 d | 55.26 | 6.29 | 20.97 | 1895 | unstable (inconsistent depths: χ²/dof 1.7) |
| 0.6669266 d | 50.07 | 6.4 | 19.83 | 2034 | unstable (inconsistent depths: χ²/dof 1.7) |
| 0.7408095 d | 39.24 | 7.22 | 15.6 | 1833 | threshold (inconsistent depths: χ²/dof 1.9) |
| 0.6456592 d | 37.52 | 6.33 | 15.02 | 2101 | threshold (inconsistent depths: χ²/dof 2.2) |
| 1.429282 d | 54.73 | 6.35 | 14.77 | 951 | alias (inconsistent depths: χ²/dof 1.7; secondary eclipse at phase 0.524, 92% of the transit's depth (SNR 13.5): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

