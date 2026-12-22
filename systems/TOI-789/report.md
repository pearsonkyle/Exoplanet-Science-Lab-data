# TOI-789

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 300710077 | 42 | 2 min | 682,491 | 2458325 to 2461046 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 42 sectors; 5-95 % range 3.011 ppt. ZTF: none (south of its sky, or too bright).

## TOI-789 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 173 | folded (SNR 18.4) | — | 0.02747 +0.00085 −0.00078 | 88.94 +0.35 −0.27 | 0.450 +0.090 −0.138 | 24.35 +1.27 −1.19 | 1.579 +0.038 −0.034 | 755 +48 −42 | ok, 173 windows |

TESS: too shallow to time transit by transit; all 226 transits folded at one period: T0 2459685.41817 ± 0.00141, P 5.4470319 ± 0.00000977 d, 724 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (TESS; one stellar density, 9.248 +1.292 −1.123 g/cm³, every a/R★ from it): Rp/R★ 0.02917 +0.00218 −0.00213, i 88.92 +0.59 −0.40°, b 0.462 +0.157 −0.257, a/R★ 24.39 +1.08 −1.03.

**Transits and velocities in one fit** (36 velocities: Gaia RVS, 36): the sets are too coarse for this planet: K < 946.3 m/s, mass < 4.217 M Jup (95%), e held.

![TOI-789 b folded, TESS](figures/TOI-789_b_tess_fold.svg)

## TOI-789 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 114 | folded (SNR 16.4) | — | 0.02737 +0.00102 −0.00107 | 89.30 +0.37 −0.26 | 0.388 +0.124 −0.201 | 31.35 +1.49 −1.47 | 1.849 +0.094 −0.070 | 749 +57 −57 | ok, 114 windows |

TESS: too shallow to time transit by transit; all 155 transits folded at one period: T0 2459689.28642 ± 0.00157, P 8.0432305 ± 0.0000161 d, 753 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (TESS; one stellar density, 9.248 +1.292 −1.123 g/cm³, every a/R★ from it): Rp/R★ 0.02975 +0.00285 −0.00276, i 88.89 +0.40 −0.28°, b 0.607 +0.148 −0.209, a/R★ 31.62 +1.41 −1.34.

**Transits and velocities in one fit** (36 velocities: Gaia RVS, 36): the sets are too coarse for this planet: K < 1867 m/s, mass < 9.274 M Jup (95%), e held.

![TOI-789 c folded, TESS](figures/TOI-789_c_tess_fold.svg)

## TOI-789 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 63 | folded (SNR 17.4) | — | 0.03242 +0.00116 −0.00117 | 89.38 +0.25 −0.15 | 0.470 +0.093 −0.184 | 43.06 +2.10 −1.90 | 2.094 +0.164 −0.064 | 1051 +76 −74 | ok, 63 windows |

TESS: too shallow to time transit by transit; all 99 transits folded at one period: T0 2459683.71738 ± 0.00177, P 12.9706890 ± 0.0000293 d, 1020 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (TESS; one stellar density, 9.248 +1.292 −1.123 g/cm³, every a/R★ from it): Rp/R★ 0.03343 +0.00162 −0.00175, i 89.56 +0.25 −0.21°, b 0.335 +0.142 −0.188, a/R★ 43.49 +1.93 −1.84.

**Transits and velocities in one fit** (36 velocities: Gaia RVS, 36): the sets are too coarse for this planet: K < 1812 m/s, mass < 10.79 M Jup (95%), e held.

![TOI-789 d folded, TESS](figures/TOI-789_d_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-789 b, TOI-789 c, TOI-789 d subtracted; 679,652 points over 2720.54 d, white noise 3209 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.20804 d | 607.7 | 2.84 | 6.278 | 17 | candidate (single event: one transit carries 51% of the SNR²; one transit deviates (epoch 10, 6.4σ; another planet's transit or a gap's edge?)) |
| 75.82302 d | 795.8 | 2.02 | 5.581 | 11 | candidate (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 10, 6.7σ; another planet's transit or a gap's edge?)) |
| 51.13298 d | 923.4 | 0.814 | 5.234 | 17 | alias (inconsistent depths: χ²/dof 5.9; odd/even depths differ by 3.1σ) |
| 48.30331 d | 805.8 | 0.938 | 5.215 | 19 | candidate |
| 68.11933 d | 544.7 | 2.48 | 5.209 | 16 | candidate (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 11, 7.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

