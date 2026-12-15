# Kepler-1439

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120578712 | 7 | 2 min, 3 min | 117,076 | 2459391 to 2460533 |
| Kepler | kplr005688790 | 5 | 29 min | 19,991 | 2455372 to 2456391 |

## Kepler-1439 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | not recovered (fold SNR 2.97) | — | — | — | — | — | — | — | not run |
| Kepler | 52 | folded (SNR 13.5) | — | 0.02807 +0.00157 −0.00159 | 89.38 +0.38 −0.34 | 0.323 +0.158 −0.197 | 29.48 +1.24 −1.48 | 2.033 +0.079 −0.086 | 788 +90 −87 | ok, 27 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.97; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 60 transits folded at one period: T0 2455881.69916 ± 0.00178, P 8.0739180 ± 0.0000488 d, 804 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1439 b folded, Kepler](figures/Kepler-1439_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1439 b subtracted; 116,560 points over 1142.48 d, white noise 39330 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 54.28106 d | 26550 | 3.78 | 6.935 | 3 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 17, 4.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.8σ (66969 and 18309 ppm): an eclipsing binary at 108.5621 d?) |
| 99.5137 d | 28630 | 3.21 | 6.866 | 2 | candidate (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 9, 4.3σ; another planet's transit or a gap's edge?)) |
| 48.54449 d | 27630 | 1.64 | 6.363 | 3 | candidate (single event: one transit carries 63% of the SNR²) |
| 60.31391 d | 22010 | 1.5 | 6.362 | 4 | candidate (single event: one transit carries 53% of the SNR²) |
| 12.46987 d | 15060 | 0.752 | 6.098 | 14 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1439 b subtracted; 19,928 points over 1018.45 d, white noise 776.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 90.72981 d | 1578 | 1.34 | 6.137 | 3 | candidate |
| 21.65312 d | 784.4 | 1.02 | 5.553 | 4 | candidate |
| 47.39696 d | 850.4 | 1.83 | 5.337 | 8 | alias |
| 15.76203 d | 574.9 | 1.15 | 4.972 | 10 | alias |
| 20.74344 d | 576.8 | 1.51 | 4.924 | 18 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

