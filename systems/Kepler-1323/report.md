# Kepler-1323

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63452310 | 9 | 30 min, 2 min | 128,523 | 2458683 to 2460533 |
| Kepler | kplr009467404 | 18 | 29 min | 65,266 | 2454954 to 2456424 |

## Kepler-1323 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 242 | not recovered (fold SNR 5.06) | — | — | — | — | — | — | — | not run |
| Kepler | 1453 | folded (SNR 73.7) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.06; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1549 transits folded at one period: T0 2455688.71815 ± 0.00147, P 0.9299052 ± 0.00000323 d, 99.7 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1323 b subtracted; 127,976 points over 1849.75 d, white noise 3100 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.57859 d | 1025 | 10.7 | 6.687 | 3 | alias (single event: one transit carries 51% of the SNR²) |
| 31.15983 d | 1143 | 1.83 | 6.247 | 7 | candidate |
| 42.60948 d | 1026 | 2.56 | 6.187 | 6 | alias |
| 6.560382 d | 383.5 | 2.45 | 5.049 | 33 | alias (odd/even depths differ by 3.3σ; odd/even depths differ by 3.4σ (681 and 162 ppm): an eclipsing binary at 13.1208 d?) |
| 1.330658 d | 323.6 | 0.665 | 4.973 | 135 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1323 b subtracted; 65,050 points over 1470.42 d, white noise 78.23 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.51167 d | 81.32 | 2.29 | 6.913 | 12 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 5, 9.2σ; another planet's transit or a gap's edge?)) |
| 1.859997 d | 7.526 | 3.98 | 6.508 | 726 | residue (inconsistent depths: χ²/dof 1.5) |
| 0.9299564 d | 5.319 | 3.68 | 6.257 | 1454 | residue (inconsistent depths: χ²/dof 1.8) |
| 3.720034 d | 10.62 | 3.48 | 6.087 | 365 | residue (inconsistent depths: χ²/dof 1.5) |
| 5.846923 d | 11.95 | 4.05 | 5.911 | 233 | candidate (one transit deviates (epoch 87, 6.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

