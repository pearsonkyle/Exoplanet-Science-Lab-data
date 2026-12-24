# Kepler-1843

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137900524 | 8 | 2 min, 10 min | 117,858 | 2459391 to 2460559 |
| Kepler | kplr005963582 | 18 | 29 min | 65,267 | 2454954 to 2456424 |

## Kepler-1843 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.75) | — | — | — | — | — | — | — | not run |
| Kepler | 51 | folded (SNR 19.4) | — | 0.01087 +0.00038 −0.00035 | 87.52 +0.28 −0.27 | 0.715 +0.040 −0.048 | 16.53 +0.85 −0.88 | 8.500 +0.261 −0.358 | 118 +8 −7 | ok, 51 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.75; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 57 transits folded at one period: T0 2455688.81434 ± 0.00706, P 25.5434323 ± 0.000425 d, 104 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1843 b folded, Kepler](figures/Kepler-1843_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1843 b subtracted; 117,381 points over 1168.55 d, white noise 4369 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.88. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 61.58978 d | 12580 | 0.49 | 10.98 | 1 |  (1 transit with data) |
| 93.31967 d | 8321 | 0.837 | 9.044 | 1 |  (1 transit with data) |
| 20.50214 d | 2539 | 0.82 | 6.943 | 8 | candidate |
| 91.75009 d | 3014 | 2.39 | 6.483 | 2 | candidate (single event: one transit carries 65% of the SNR²) |
| 64.87164 d | 2180 | 4.38 | 6.458 | 2 | candidate (single event: one transit carries 75% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1843 b subtracted; 65,073 points over 1470.42 d, white noise 116.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 61.59197 d | 97.86 | 3.45 | 6.905 | 17 | candidate (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 11, 8.2σ; another planet's transit or a gap's edge?)) |
| 23.40986 d | 41.25 | 5.66 | 6.887 | 58 | unstable (one transit deviates (epoch 30, 7.7σ; another planet's transit or a gap's edge?)) |
| 94.38648 d | 72.96 | 7.95 | 6.66 | 12 | candidate (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 5, 6.3σ; another planet's transit or a gap's edge?)) |
| 11.70506 d | 26.24 | 5.29 | 6.009 | 118 | alias (one transit deviates (epoch 61, 7.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.3σ (42 and 14 ppm): an eclipsing binary at 23.4101 d?) |
| 10.83434 d | 40.74 | 1.8 | 5.696 | 128 | candidate (one transit deviates (epoch 66, 8.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)
