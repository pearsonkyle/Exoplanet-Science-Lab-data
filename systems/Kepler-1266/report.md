# Kepler-1266

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158167159 | 2 | 2 min | 29,552 | 2460480 to 2460533 |
| Kepler | kplr007183745 | 14 | 29 min | 54,964 | 2455185 to 2456424 |

## Kepler-1266 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.04) | — | — | — | — | — | — | — | not run |
| Kepler | 41 | folded (SNR 16.1) | — | 0.02292 +0.00093 −0.00090 | 89.62 +0.24 −0.22 | 0.327 +0.166 −0.198 | 48.33 +2.37 −2.46 | 4.326 +0.198 −0.210 | 526 +43 −40 | ok, 41 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.04; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 44 transits folded at one period: T0 2455813.34561 ± 0.00358, P 28.4749230 ± 0.000285 d, 549 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1266 b folded, Kepler](figures/Kepler-1266_b_kepler_fold.svg)

## Kepler-1266 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 3) | — | — | — | — | — | — | — | not run |
| Kepler | 232 | folded (SNR 13.9) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 251 transits folded at one period: T0 2455804.36555 ± 0.00156, P 4.8663461 ± 0.00003 d, 300 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1266 b, Kepler-1266 c subtracted; 29,363 points over 53.2488 d, white noise 70580 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.99471 d | 42210 | 2.64 | 7.648 | 3 | residue (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 2, -3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ (104544 and 33243 ppm): an eclipsing binary at 37.9894 d?) |
| 13.605 d | 67600 | 1.52 | 7.37 | 2 | candidate (single event: one transit carries 74% of the SNR²) |
| 17.86114 d | 67750 | 1.06 | 6.498 | 2 | candidate (single event: one transit carries 84% of the SNR²) |
| 12.50324 d | 26220 | 2.71 | 6.226 | 5 | candidate (single event: one transit carries 54% of the SNR²) |
| 9.492718 d | 29480 | 2.1 | 6.197 | 5 | residue (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 9.6; odd/even depths differ by 4.2σ; odd/even depths differ by 4.2σ (5872 and 46374 ppm): an eclipsing binary at 18.9854 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1266 b, Kepler-1266 c subtracted; 54,797 points over 1238.54 d, white noise 547.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.68516 d | 255.8 | 1.53 | 5.671 | 61 | alias |
| 1.777642 d | 133.8 | 0.533 | 5.462 | 0 |  (0 transits with data) |
| 3.502343 d | 159.1 | 0.728 | 5.426 | 0 |  (0 transits with data) |
| 1.016774 d | 120.3 | 0.347 | 5.383 | 0 |  (0 transits with data) |
| 2.633412 d | 176.6 | 0.403 | 5.334 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

