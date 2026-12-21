# Kepler-167

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137686948 | 8 | 30 min, 2 min | 130,281 | 2458683 to 2460559 |
| Kepler | kplr003239945 | 33 | 29 min, 59 s | 1,076,906 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 9.581 ppt. ZTF g: 18.2 d in 1 of 9 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 10 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-167 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 45 | not recovered (fold SNR 3.06) | — | — | — | — | — | — | — | not run |
| Kepler | 287 | folded (SNR 55.2) | — | 0.01880 +0.00037 −0.00037 | 89.40 +0.40 −0.52 | 0.142 +0.123 −0.096 | 13.69 +0.26 −0.28 | 2.465 +0.036 −0.041 | 353 +14 −14 | ok, 96 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.06; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 310 transits folded at one period: T0 2455695.59299 ± 0.00212, P 4.3931646 ± 0.0000221 d, 356 ppm in the fold.

Kepler fit: 96 of 286 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 2.614 +0.182 −0.175 g/cm³, every a/R★ from it): Rp/R★ 0.01888 +0.00096 −0.00091, i 88.81 +0.76 −0.72°, b 0.287 +0.176 −0.183, a/R★ 13.87 +0.32 −0.32.

**Transits and velocities in one fit** (21 velocities: Gaia RVS, 21): the sets are too coarse for this planet: K < 5683 m/s, mass < 40.32 M Jup (95%), e held.

![Kepler-167 b folded, Kepler](figures/Kepler-167_b_kepler_fold.svg)

## Kepler-167 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | not recovered (fold SNR 3.13) | — | — | — | — | — | — | — | not run |
| Kepler | 171 | folded (SNR 43.5) | — | 0.01834 +0.00041 −0.00040 | 89.51 +0.32 −0.38 | 0.167 +0.123 −0.110 | 19.64 +0.33 −0.58 | 2.887 +0.033 −0.032 | 336 +15 −14 | ok, 85 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.13; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 185 transits folded at one period: T0 2455692.87200 ± 0.0025, P 7.4061196 ± 0.000044 d, 332 ppm in the fold.

Kepler fit: 85 of 170 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 2.614 +0.182 −0.175 g/cm³, every a/R★ from it): Rp/R★ 0.01862 +0.00072 −0.00078, i 89.65 +0.24 −0.35°, b 0.120 +0.119 −0.083, a/R★ 19.64 +0.45 −0.45.

**Transits and velocities in one fit** (22 velocities: Gaia RVS, 22): the sets are too coarse for this planet: K < 11930 m/s, mass < 103.7 M Jup (95%), e held.

![Kepler-167 c folded, Kepler](figures/Kepler-167_c_kepler_fold.svg)

## Kepler-167 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 2.77) | — | — | — | — | — | — | — | not run |
| Kepler | 58 | folded (SNR 14.7) | — | 0.01406 +0.00069 −0.00079 | 89.12 +0.16 −0.12 | 0.629 +0.064 −0.111 | 40.61 +1.44 −1.50 | 3.247 +0.295 −0.171 | 198 +20 −22 | ok, 57 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.77; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 64 transits folded at one period: T0 2455691.59134 ± 0.00272, P 21.8038584 ± 0.000141 d, 183 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 2.614 +0.182 −0.175 g/cm³, every a/R★ from it): Rp/R★ 0.01244 +0.00142 −0.00141, i 89.33 +0.36 −0.27°, b 0.470 +0.183 −0.254, a/R★ 40.35 +0.92 −0.92.

**Transits and velocities in one fit** (19 velocities: Gaia RVS, 19): the sets are too coarse for this planet: K < 4779 m/s, mass < 57.6 M Jup (95%), e held.

![Kepler-167 d folded, Kepler](figures/Kepler-167_d_kepler_fold.svg)

## Kepler-167 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 2 | 2 | 3.62 | 0.12543 +0.00173 −0.00181 | 89.96 +0.01 −0.01 | 0.376 +0.063 −0.078 | 567.71 +15.33 −15.45 | 16.341 +0.139 −0.138 | 15733 +437 −450 | ok, 2 windows |

**Timing:** 2 times: too few for a line.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 2.614 +0.182 −0.175 g/cm³, every a/R★ from it): Rp/R★ 0.12470 +0.00134 −0.00154, i 89.97 +0.01 −0.01°, b 0.329 +0.060 −0.076, a/R★ 541.24 +12.30 −12.35.

**Transits and velocities in one fit** (22 velocities: Gaia RVS, 22): the sets are too coarse for this planet: K < 6481 m/s, mass < 328.2 M Jup (95%), e held. The catalogue: K 23.7 m/s, 1.01 M Jup, e 0.29.

![Kepler-167 e folded, Kepler](figures/Kepler-167_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-167 b, Kepler-167 c, Kepler-167 d, Kepler-167 e subtracted; 129,791 points over 1875.84 d, white noise 10180 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 36.9. Listed: 86.3851 d (61410 ppm, SNR 48, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.3851 d | 61410 | 3.04 | 48 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 73.4σ; another planet's transit or a gap's edge?)) |
| 69.10583 d | 86050 | 1.23 | 43.04 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 60.5σ; another planet's transit or a gap's edge?)) |
| 85.46567 d | 49600 | 2.82 | 41.99 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 77.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 85.4σ; odd/even depths differ by 85.9σ (4913 and 275643 ppm): an eclipsing binary at 170.9313 d?) |
| 96.75405 d | 41550 | 3.08 | 39.47 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 80.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 86.5σ; odd/even depths differ by 87.5σ (4278 and 270122 ppm): an eclipsing binary at 193.5081 d?) |
| 82.86974 d | 41430 | 3.06 | 39.26 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 80.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-167 b, Kepler-167 c, Kepler-167 d, Kepler-167 e subtracted; 1,073,716 points over 1459.46 d, white noise 1033 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.18592 d | 221.2 | 2.36 | 8.011 | 16 | threshold (inconsistent depths: χ²/dof 11.6) |
| 99.44734 d | 341.1 | 1.2 | 7.225 | 9 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 14, 12.7σ; another planet's transit or a gap's edge?)) |
| 52.159 d | 215.5 | 1.38 | 7.023 | 22 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 27, 15.4σ; another planet's transit or a gap's edge?)) |
| 21.29628 d | 81.41 | 3.2 | 6.748 | 62 | unstable (inconsistent depths: χ²/dof 4.2) |
| 80.93393 d | 149.3 | 3.48 | 6.5 | 15 | alias (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 11, 7.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-167 b, Kepler-167 c, Kepler-167 d, Kepler-167 e subtracted; 1,203,507 points over 5594.69 d, white noise 1123 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 40.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 43.65136 d | 121.3 | 2.24 | 5.99 | 35 | alias (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 22, 9.7σ; another planet's transit or a gap's edge?)) |
| 80.50277 d | 110.3 | 4.63 | 5.699 | 18 | alias (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 11, 8.9σ; another planet's transit or a gap's edge?)) |
| 21.96496 d | 79.22 | 2.44 | 5.566 | 65 | residue (one transit deviates (epoch 59, 3.5σ; another planet's transit or a gap's edge?)) |
| 42.07443 d | 126.2 | 1.52 | 5.175 | 37 | alias (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 34, 13.1σ; another planet's transit or a gap's edge?)) |
| 44.44975 d | 80.91 | 3.79 | 4.915 | 33 | alias (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 21, 7.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

