# Kepler-173

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 378160351 | 4 | 2 min | 72,843 | 2460313 to 2460559 |
| Kepler | kplr006451936 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-173 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | not recovered (fold SNR 3.42) | — | — | — | — | — | — | — | not run |
| Kepler | 321 | folded (SNR 23.4) | — | 0.01230 +0.00045 −0.00048 | 85.95 +0.45 −0.45 | 0.692 +0.043 −0.054 | 9.76 +0.46 −0.42 | 2.465 +0.113 −0.088 | 151 +11 −12 | ok, 173 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.42; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 339 transits folded at one period: T0 2455695.81927 ± 0.00206, P 4.2637227 ± 0.0000209 d, 141 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-173 b folded, Kepler](figures/Kepler-173_b_kepler_fold.svg)

## Kepler-173 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 3.31) | — | — | — | — | — | — | — | not run |
| Kepler | 169 | folded (SNR 72.3) | — | 0.02435 +0.00037 −0.00037 | 87.22 +0.26 −0.24 | 0.701 +0.031 −0.036 | 14.44 +0.65 −0.58 | 3.165 +0.045 −0.041 | 593 +18 −18 | ok, 164 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.31; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 181 transits folded at one period: T0 2455692.00031 ± 0.00272, P 8.0057809 ± 0.0000516 d, 541 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-173 c folded, Kepler](figures/Kepler-173_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-173 b, Kepler-173 c subtracted; 72,502 points over 246.344 d, white noise 12340 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.164519 d | 1658 | 1.4 | 6.522 | 84 | candidate |
| 0.6655008 d | 1407 | 0.99 | 6.52 | 156 | alias |
| 0.4999391 d | 1909 | 0.401 | 6.438 | 205 | candidate |
| 0.831902 d | 1333 | 1.37 | 6.269 | 124 | candidate |
| 1.497328 d | 3026 | 0.416 | 6.083 | 70 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-173 b, Kepler-173 c subtracted; 64,553 points over 1459.45 d, white noise 196.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 64.48913 d | 160.9 | 2.25 | 6.651 | 21 | alias (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 16, 9.4σ; another planet's transit or a gap's edge?)) |
| 66.6252 d | 117.2 | 4.2 | 6.579 | 20 | candidate (single event: one transit carries 51% of the SNR²; one transit deviates (epoch 7, 5.9σ; another planet's transit or a gap's edge?)) |
| 24.14056 d | 132.8 | 1.22 | 6.482 | 26 | candidate |
| 56.37463 d | 90.57 | 6.47 | 6.34 | 20 | candidate (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 18, 9.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 4.2σ (43 and 167 ppm): an eclipsing binary at 112.7493 d?) |
| 4.883787 d | 35.29 | 2.64 | 5.649 | 271 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

