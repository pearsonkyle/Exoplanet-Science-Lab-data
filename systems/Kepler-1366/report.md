# Kepler-1366

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120421638 | 6 | 2 min | 104,816 | 2459391 to 2460533 |
| Kepler | kplr006186964 | 10 | 29 min | 40,345 | 2455185 to 2456391 |

## Kepler-1366 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 70 | not recovered (fold SNR 3.25) | — | — | — | — | — | — | — | not run |
| Kepler | 383 | folded (SNR 18.4) | — | 0.02281 +0.00091 −0.00086 | 84.16 +0.54 −0.49 | 0.797 +0.032 −0.038 | 7.85 +0.42 −0.39 | 1.357 +0.069 −0.062 | 520 +42 −39 | ok, 379 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.25; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 418 transits folded at one period: T0 2455787.36734 ± 0.00113, P 2.1645625 ± 0.00000705 d, 419 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1366 b folded, Kepler](figures/Kepler-1366_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1366 b subtracted; 104,371 points over 1142.48 d, white noise 60900 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 5.4. Listed: 56.15806 d (95950 ppm, SNR 9.125, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 56.15806 d | 95950 | 0.76 | 9.125 | 2 | candidate (single event: one transit carries 58% of the SNR²) |
| 86.89334 d | 76890 | 0.97 | 7.871 | 2 | candidate (single event: one transit carries 76% of the SNR²) |
| 79.64585 d | 78110 | 0.895 | 7.617 | 2 | alias (single event: one transit carries 79% of the SNR²) |
| 73.07894 d | 67980 | 1.05 | 7.553 | 2 | candidate (single event: one transit carries 78% of the SNR²) |
| 91.34827 d | 66990 | 1.15 | 7.511 | 2 | candidate (single event: one transit carries 78% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1366 b subtracted; 40,231 points over 1205.5 d, white noise 640.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.91. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 62.84897 d | 810.4 | 1.38 | 6.502 | 10 | candidate (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 6, 4.4σ; another planet's transit or a gap's edge?)) |
| 96.60767 d | 844.6 | 1.73 | 6.325 | 9 | alias (inconsistent depths: χ²/dof 6.6) |
| 69.19404 d | 748 | 1.84 | 5.909 | 8 | alias (one transit deviates (epoch 6, 5.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ (323 and 1148 ppm): an eclipsing binary at 138.3881 d?) |
| 0.6859801 d | 63.65 | 1.61 | 5.43 | 1186 | candidate (inconsistent depths: χ²/dof 1.3) |
| 20.23538 d | 380.5 | 1.16 | 5.328 | 15 | candidate (one transit deviates (epoch 19, 4.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

