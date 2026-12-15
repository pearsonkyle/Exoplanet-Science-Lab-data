# Kepler-1791

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164728985 | 9 | 30 min, 10 min, 2 min | 67,170 | 2458683 to 2460533 |
| Kepler | kplr007097965 | 14 | 29 min | 50,642 | 2454954 to 2456391 |

## Kepler-1791 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 28 | not recovered (fold SNR 2.65) | — | — | — | — | — | — | — | not run |
| Kepler | 131 | folded (SNR 30) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.65; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 151 transits folded at one period: T0 2455672.16211 ± 0.00135, P 7.7209028 ± 0.0000251 d, 236 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1791 b subtracted; 66,777 points over 1849.77 d, white noise 4031 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.5433 d | 5320 | 5.28 | 8.843 | 2 | candidate (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 3, -2.7σ; another planet's transit or a gap's edge?)) |
| 67.65167 d | 6093 | 3.51 | 8.39 | 3 | candidate (single event: one transit carries 84% of the SNR²) |
| 76.6157 d | 5191 | 3.48 | 8.356 | 3 | candidate (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 9, 3.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.2σ (8837 and 3298 ppm): an eclipsing binary at 153.2314 d?) |
| 75.73981 d | 4719 | 3.77 | 7.906 | 3 | candidate (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 9, 3.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.7σ (8586 and 2705 ppm): an eclipsing binary at 151.4796 d?) |
| 49.28673 d | 3504 | 3.77 | 7.599 | 4 | candidate (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 14, 5.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.5σ (1768 and 6028 ppm): an eclipsing binary at 98.5735 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1791 b subtracted; 50,438 points over 1437.38 d, white noise 134.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.0518 d | 79.5 | 6.96 | 5.897 | 11 | candidate |
| 6.992003 d | 48.12 | 1.21 | 5.868 | 70 | unstable |
| 33.06789 d | 41.73 | 7.49 | 5.511 | 32 | candidate |
| 6.739395 d | 16.95 | 7.99 | 5.104 | 155 | candidate |
| 51.10362 d | 43.72 | 8.67 | 4.827 | 19 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

