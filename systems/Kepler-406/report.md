# Kepler-406

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63066101 | 9 | 30 min, 10 min, 2 min | 84,644 | 2458683 to 2460559 |
| Kepler | kplr008753657 | 40 | 29 min, 59 s | 1,414,678 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 2.988 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-406 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 95 | not recovered (fold SNR 4.18) | — | — | — | — | — | — | — | not run |
| Kepler | 522 | folded (SNR 78.4) | — | 0.01197 +0.00023 −0.00024 | 88.99 +0.71 −0.94 | 0.124 +0.111 −0.087 | 7.04 +0.14 −0.14 | 2.645 +0.041 −0.054 | 143 +6 −6 | ok, 87 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.18; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 566 transits folded at one period: T0 2455687.67314 ± 0.00234, P 2.4263040 ± 0.0000134 d, 157 ppm in the fold.

Kepler fit: 87 of 519 windows fitted (one in 6), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.140 +0.098 −0.089 g/cm³, every a/R★ from it): Rp/R★ 0.01319 +0.00043 −0.00045, i 88.97 +0.74 −1.04°, b 0.127 +0.123 −0.091, a/R★ 7.08 +0.20 −0.19.

**Transits and velocities in one fit** (41 velocities: Gaia RVS, 41): the sets are too coarse for this planet: K < 1234 m/s, mass < 8.643 M Jup (95%), e held. The catalogue: K 2.89 m/s, 0.02 M Jup, e 0.

![Kepler-406 b folded, Kepler](figures/Kepler-406_b_kepler_fold.svg)

## Kepler-406 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 43 | not recovered (fold SNR 3.26) | — | — | — | — | — | — | — | not run |
| Kepler | 269 | folded (SNR 21.6) | — | 0.00756 +0.00032 −0.00029 | 89.17 +0.59 −0.82 | 0.159 +0.155 −0.114 | 10.93 +0.39 −0.36 | 3.194 +0.115 −0.146 | 57 +5 −4 | ok, 68 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.26; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 298 transits folded at one period: T0 2455686.61454 ± 0.0027, P 4.6233418 ± 0.0000294 d, 51.1 ppm in the fold.

Kepler fit: 68 of 269 windows fitted (one in 4), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.140 +0.098 −0.089 g/cm³, every a/R★ from it): Rp/R★ 0.00774 +0.00089 −0.00102, i 86.64 +1.05 −0.69°, b 0.640 +0.123 −0.198, a/R★ 10.88 +0.30 −0.29.

**Transits and velocities in one fit** (41 velocities: Gaia RVS, 41): the sets are too coarse for this planet: K < 1456 m/s, mass < 12.76 M Jup (95%), e held. The catalogue: K 1 m/s, 0.009 M Jup, e 0.

![Kepler-406 c folded, Kepler](figures/Kepler-406_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-406 b, Kepler-406 c subtracted; 84,221 points over 1875.84 d, white noise 1894 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 16.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.77692 d | 279200 | 0.319 | 138.6 | 0 | residue (0 transits with data) |
| 63.83196 d | 279200 | 0.319 | 138.6 | 0 | residue (0 transits with data) |
| 98.23323 d | 278000 | 0.29 | 124.9 | 0 | threshold (0 transits with data) |
| 99.38504 d | 278000 | 0.29 | 124.9 | 0 | threshold (0 transits with data) |
| 68.76298 d | 277500 | 0.29 | 124.9 | 0 | threshold (0 transits with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-406 b, Kepler-406 c subtracted; 1,410,046 points over 1470.43 d, white noise 426.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.35153 d | 170.6 | 1.31 | 9.386 | 11 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 14, 21.3σ; another planet's transit or a gap's edge?)) |
| 6.388448 d | 50.69 | 0.569 | 7.729 | 151 | candidate |
| 78.5392 d | 62.74 | 3.99 | 7.585 | 16 | residue (one transit deviates (epoch 7, 5.3σ; another planet's transit or a gap's edge?)) |
| 42.81576 d | 65.44 | 2.17 | 7.449 | 30 | threshold (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 34, 20.4σ; another planet's transit or a gap's edge?)) |
| 83.49678 d | 44.98 | 7.67 | 7.302 | 15 | residue (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 6, 6.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-406 b, Kepler-406 c subtracted; 1,495,107 points over 5605.67 d, white noise 431.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 24.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 40.37032 d | 74.46 | 0.824 | 5.664 | 31 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 36, 19.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.7σ (28 and 125 ppm): an eclipsing binary at 80.7406 d?) |
| 43.07544 d | 58.65 | 1.07 | 5.01 | 30 | candidate (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 26, 6.5σ; another planet's transit or a gap's edge?)) |
| 34.65411 d | 34.58 | 2.65 | 4.782 | 41 | candidate (one transit deviates (epoch 33, 4.3σ; another planet's transit or a gap's edge?)) |
| 38.79247 d | 32.45 | 2.91 | 4.772 | 39 | alias |
| 82.98756 d | 50.95 | 2.44 | 4.761 | 20 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)
