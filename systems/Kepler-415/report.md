# Kepler-415

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138365520 | 8 | 2 min | 148,143 | 2459391 to 2460559 |
| Kepler | kplr003554031 | 12 | 29 min, 59 s | 140,933 | 2455185 to 2456424 |

## Kepler-415 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 51 | not recovered (fold SNR 3.34) | — | — | — | — | — | — | — | not run |
| Kepler | 188 | folded (SNR 14) | — | 0.02120 +0.00088 −0.00085 | 89.35 +0.46 −0.59 | 0.171 +0.147 −0.120 | 14.97 +0.56 −0.50 | 2.126 +0.062 −0.071 | 449 +38 −36 | ok, 141 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.34; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 204 transits folded at one period: T0 2455804.09470 ± 0.00184, P 4.1763556 ± 0.0000215 d, 448 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-415 b folded, Kepler](figures/Kepler-415_b_kepler_fold.svg)

## Kepler-415 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 24 | not recovered (fold SNR 2.59) | — | — | — | — | — | — | — | not run |
| Kepler | 88 | folded (SNR 24.8) | — | 0.03123 +0.00110 −0.00094 | 89.38 +0.40 −0.40 | 0.277 +0.152 −0.178 | 25.34 +0.95 −1.16 | 2.606 +0.066 −0.116 | 975 +70 −58 | ok, 82 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.59; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 100 transits folded at one period: T0 2455805.61413 ± 0.00209, P 8.7079347 ± 0.0000509 d, 1080 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-415 c folded, Kepler](figures/Kepler-415_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-415 b, Kepler-415 c subtracted; 147,610 points over 1168.55 d, white noise 63050 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.27789 d | 37070 | 4.99 | 9.17 | 2 | candidate (single event: one transit carries 82% of the SNR²) |
| 77.9759 d | 35740 | 4.99 | 8.812 | 2 | alias (single event: one transit carries 86% of the SNR²) |
| 86.61597 d | 34370 | 4.59 | 8.638 | 2 | alias (single event: one transit carries 86% of the SNR²) |
| 57.74398 d | 34370 | 4.59 | 8.638 | 2 | alias (single event: one transit carries 86% of the SNR²) |
| 43.30799 d | 34370 | 4.59 | 8.638 | 2 | alias (single event: one transit carries 86% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-415 b, Kepler-415 c subtracted; 140,490 points over 1238.54 d, white noise 824.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.68. Listed: 14.86228 d (628.2 ppm, SNR 11.7, 50 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.86228 d | 628.2 | 2.75 | 11.7 | 50 | threshold |
| 29.72461 d | 628.8 | 2.99 | 8.857 | 25 | alias (secondary eclipse at phase 0.500, 90% of the transit's depth (SNR 7.7): a companion that bright is a star (eclipsing binary)) |
| 7.430966 d | 312.5 | 2.61 | 8.035 | 101 | alias (inconsistent depths: χ²/dof 2.0; odd/even depths differ by 7.8σ; odd/even depths differ by 7.3σ (51 and 618 ppm): an eclipsing binary at 14.8619 d?) |
| 48.52993 d | 478.3 | 3.53 | 5.641 | 15 | candidate (one transit deviates (epoch 18, 4.5σ; another planet's transit or a gap's edge?)) |
| 81.03795 d | 1050 | 1.21 | 5.489 | 6 | candidate (single event: one transit carries 54% of the SNR²; one transit deviates (epoch 12, 3.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

