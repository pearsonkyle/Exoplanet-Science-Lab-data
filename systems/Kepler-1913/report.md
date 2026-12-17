# Kepler-1913

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159304134 | 2 | 2 min | 29,703 | 2460480 to 2460533 |
| Kepler | kplr008620402 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1913 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.3) | — | — | — | — | — | — | — | not run |
| Kepler | 91 | folded (SNR 11.6) | — | 0.01285 +0.00058 −0.00053 | 89.41 +0.37 −0.37 | 0.294 +0.154 −0.182 | 28.42 +1.22 −1.59 | 3.680 +0.119 −0.100 | 165 +15 −13 | ok, 91 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.3; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 103 transits folded at one period: T0 2455694.00696 ± 0.00336, P 14.1960745 ± 0.000113 d, 146 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1913 b folded, Kepler](figures/Kepler-1913_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1913 b subtracted; 29,512 points over 53.2491 d, white noise 20230 ppm; periods 0.5 to 26.625 d; the periodogram's noise floor is SNR 3.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.267821 d | 7351 | 0.326 | 5.379 | 33 | candidate |
| 4.280368 d | 7521 | 0.926 | 5.12 | 10 | candidate |
| 1.226902 d | 5939 | 0.424 | 4.961 | 33 | candidate |
| 3.197892 d | 6020 | 1.07 | 4.789 | 12 | candidate |
| 3.701763 d | 6215 | 1.13 | 4.774 | 11 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1913 b subtracted; 64,587 points over 1459.45 d, white noise 292.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.48705 d | 201.6 | 4.6 | 7.239 | 15 | candidate (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 10, 9.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.0σ (97 and 322 ppm): an eclipsing binary at 188.9741 d?) |
| 93.11114 d | 200.1 | 5.81 | 7.02 | 12 | alias (single event: one transit carries 63% of the SNR²; inconsistent depths: χ²/dof 17.4; odd/even depths differ by 6.5σ; odd/even depths differ by 6.2σ (-8 and 347 ppm): an eclipsing binary at 186.2223 d?) |
| 77.05134 d | 209.1 | 3.95 | 6.925 | 15 | alias (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 12, 9.6σ; another planet's transit or a gap's edge?)) |
| 71.65522 d | 203.4 | 3.29 | 6.651 | 18 | candidate (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 13, 9.4σ; another planet's transit or a gap's edge?)) |
| 46.22308 d | 144.6 | 4.01 | 6.362 | 26 | alias (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 20, 9.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

