# Kepler-927

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122066280 | 4 | 2 min | 71,170 | 2460313 to 2460559 |
| Kepler | kplr006034945 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-927 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 3.04) | — | — | — | — | — | — | — | not run |
| Kepler | 148 | folded (SNR 22.6) | — | 0.01445 +0.00032 −0.00034 | 89.82 +0.14 −0.23 | 0.052 +0.068 −0.039 | 16.67 +0.33 −0.27 | 4.226 +0.069 −0.084 | 209 +9 −10 | ok, not converged, 144 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.04; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 159 transits folded at one period: T0 2455696.17959 ± 0.00399, P 9.1149406 ± 0.0000863 d, 190 ppm in the fold.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-927 b folded, Kepler](figures/Kepler-927_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-927 b subtracted; 70,756 points over 246.344 d, white noise 19340 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 4.46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.17441 d | 11210 | 4.18 | 7.99 | 3 | candidate (single event: one transit carries 63% of the SNR²) |
| 44.00672 d | 13370 | 2.76 | 7.748 | 2 | candidate (single event: one transit carries 72% of the SNR²) |
| 28.82876 d | 8341 | 5.1 | 7.706 | 4 | candidate |
| 13.30338 d | 4515 | 5.04 | 6.798 | 8 | candidate |
| 23.04336 d | 9426 | 2.18 | 6.673 | 4 | candidate (single event: one transit carries 64% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-927 b subtracted; 64,549 points over 1459.45 d, white noise 256.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.69. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.07012 d | 259 | 7.23 | 13.3 | 17 | residue (single event: one transit carries 57% of the SNR²; inconsistent depths: χ²/dof 17.0) |
| 91.18153 d | 265 | 6.92 | 11.69 | 13 | residue (inconsistent depths: χ²/dof 19.1; odd/even depths differ by 3.3σ; odd/even depths differ by 3.4σ (195 and 347 ppm): an eclipsing binary at 182.3631 d?; secondary eclipse at phase 0.800, 69% of the transit's depth (SNR 8.6): a companion that bright is a star (eclipsing binary)) |
| 96.72359 d | 225.3 | 6.93 | 10.47 | 15 | threshold (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 21.0) |
| 48.35737 d | 139.4 | 8.76 | 10.29 | 29 | threshold (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 15.9; odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (89 and 185 ppm): an eclipsing binary at 96.7147 d?) |
| 18.23474 d | 97.64 | 6.89 | 9.967 | 71 | residue (inconsistent depths: χ²/dof 9.6) |

![Periodogram, Kepler](figures/residual_kepler.svg)

