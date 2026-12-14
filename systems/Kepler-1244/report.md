# Kepler-1244

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123447592 | 12 | 2 min | 202,159 | 2458683 to 2460559 |
| Kepler | kplr009753154 | 28 | 29 min, 59 s | 680,824 | 2454954 to 2456424 |

## Kepler-1244 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 78 | not recovered (fold SNR 3.18) | — | — | — | — | — | — | — | not run |
| Kepler | 340 | folded (SNR 10.5) | — | 0.00633 +0.00075 −0.00076 | 84.88 +3.26 −3.79 | 0.593 +0.213 −0.342 | 6.51 +1.56 −1.45 | 3.433 +0.512 −0.439 | 40 +10 −9 | ok, 113 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.18; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 364 transits folded at one period: T0 2455687.54870 ± 0.00286, P 3.7042871 ± 0.0000251 d, 49 ppm in the fold.

Kepler fit: 113 of 338 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

![Kepler-1244 b folded, Kepler](figures/Kepler-1244_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1244 b subtracted; 201,266 points over 1875.85 d, white noise 3321 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.97. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.27063 d | 1214 | 6.66 | 7.942 | 3 | alias (single event: one transit carries 51% of the SNR²) |
| 91.64771 d | 1748 | 4.38 | 7.715 | 2 | alias (single event: one transit carries 61% of the SNR²) |
| 88.61317 d | 1701 | 4.38 | 7.126 | 2 | candidate (single event: one transit carries 67% of the SNR²) |
| 74.80477 d | 947.9 | 4.32 | 6.659 | 5 | alias (one transit deviates (epoch 22, 2.5σ; another planet's transit or a gap's edge?)) |
| 45.94887 d | 846.4 | 4.39 | 6.507 | 6 | candidate (one transit deviates (epoch 36, 3.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.6σ (1872 and 661 ppm): an eclipsing binary at 91.8977 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1244 b subtracted; 678,315 points over 1470.43 d, white noise 89.48 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.61. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.464317 d | 26.23 | 8.02 | 5.565 | 196 | alias |
| 4.609134 d | 34.58 | 1.17 | 5.423 | 168 | alias |
| 1.110996 d | 12.23 | 4.46 | 5.23 | 1135 | candidate |
| 4.443716 d | 22.83 | 5.31 | 5.19 | 287 | candidate |
| 1.196572 d | 9.208 | 9.64 | 5.002 | 1060 | alias (inconsistent depths: χ²/dof 1.2) |

![Periodogram, Kepler](figures/residual_kepler.svg)

