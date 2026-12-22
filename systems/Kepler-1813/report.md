# Kepler-1813

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 424864367 | 5 | 2 min | 87,229 | 2459391 to 2460559 |
| Kepler | kplr011030475 | 27 | 29 min, 59 s | 680,367 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 26.39 ppt. ZTF g: 14.68 d in 1 of 8 seasons (not reliable), rms beyond its errors 12.93 mmag (an upper bound). ZTF r: 15.08 d in 1 of 8 seasons (not reliable), rms beyond its errors 7.578 mmag (an upper bound).

## Kepler-1813 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 45 | not recovered (fold SNR 3.13) | — | — | — | — | — | — | — | not run |
| Kepler | 440 | folded (SNR 18.6) | — | 0.01555 +0.00083 −0.00076 | 87.64 +1.38 −0.97 | 0.417 +0.145 −0.233 | 10.09 +0.60 −0.65 | 1.977 +0.083 −0.112 | 242 +27 −23 | ok, 219 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.13; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 478 transits folded at one period: T0 2455695.15450 ± 0.0015, P 2.8181523 ± 0.00001 d, 258 ppm in the fold.

Kepler fit: 219 of 438 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1813 b folded, Kepler](figures/Kepler-1813_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1813 b subtracted; 86,872 points over 1168.55 d, white noise 33750 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 5.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.30606 d | 25790 | 1.61 | 7.419 | 2 | alias (single event: one transit carries 53% of the SNR²) |
| 48.20404 d | 25790 | 1.61 | 7.419 | 2 | alias (single event: one transit carries 53% of the SNR²) |
| 80.34007 d | 25740 | 1.61 | 7.411 | 2 | alias (single event: one transit carries 53% of the SNR²) |
| 55.62005 d | 25720 | 1.61 | 7.407 | 2 | alias (single event: one transit carries 53% of the SNR²) |
| 60.25505 d | 25670 | 1.61 | 7.397 | 2 | alias (single event: one transit carries 53% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1813 b subtracted; 678,410 points over 1459.46 d, white noise 459.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.4. Listed: 0.7619626 d (150.2 ppm, SNR 17.45, 1235 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7619626 d | 150.2 | 1.3 | 17.45 | 1235 | threshold (inconsistent depths: χ²/dof 1.3) |
| 1.523927 d | 168.6 | 1.18 | 13.23 | 490 | alias (secondary eclipse at phase 0.500, 87% of the transit's depth (SNR 11.4): a companion that bright is a star (eclipsing binary)) |
| 2.285899 d | 171.3 | 1.24 | 11.16 | 363 | alias (secondary eclipse at phase 0.667, 84% of the transit's depth (SNR 9.5): a companion that bright is a star (eclipsing binary)) |
| 3.04784 d | 174 | 1.21 | 9.781 | 264 | alias (one transit deviates (epoch 344, 8.7σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.251, 93% of the transit's depth (SNR 9.1): a companion that bright is a star (eclipsing binary)) |
| 3.809871 d | 187.5 | 1.3 | 9.73 | 244 | alias (one transit deviates (epoch 275, 10.4σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.400, 78% of the transit's depth (SNR 7.6): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1813 b subtracted; 765,630 points over 5594.69 d, white noise 2114 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.88. Listed: 0.7619641 d (152.6 ppm, SNR 18.41, 1398 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7619641 d | 152.6 | 1.3 | 18.41 | 1398 | threshold (inconsistent depths: χ²/dof 1.4) |
| 1.523928 d | 163.2 | 1.28 | 13.85 | 682 | alias (one transit deviates (epoch 354, -5.5σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.497, 88% of the transit's depth (SNR 12.1): a companion that bright is a star (eclipsing binary)) |
| 2.285891 d | 169.5 | 1.29 | 11.69 | 451 | alias (secondary eclipse at phase 0.664, 86% of the transit's depth (SNR 10.1): a companion that bright is a star (eclipsing binary)) |
| 86.93762 d | 610.5 | 3.04 | 10.61 | 16 | threshold (single event: one transit carries 66% of the SNR²; inconsistent depths: χ²/dof 27.2; odd/even depths differ by 7.6σ; odd/even depths differ by 7.6σ (103 and 988 ppm): an eclipsing binary at 173.8752 d?) |
| 3.047843 d | 173.2 | 1.31 | 10.51 | 360 | alias (one transit deviates (epoch 344, 14.1σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.752, 88% of the transit's depth (SNR 9.3): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

