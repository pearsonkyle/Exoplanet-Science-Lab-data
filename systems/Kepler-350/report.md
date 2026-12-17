# Kepler-350

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120498491 | 7 | 30 min, 10 min, 2 min | 50,333 | 2458683 to 2460533 |
| Kepler | kplr004636578 | 27 | 29 min, 59 s | 680,360 | 2454965 to 2456424 |

## Kepler-350 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 2.15) | — | — | — | — | — | — | — | not run |
| Kepler | 110 | folded (SNR 11.2) | — | 0.00896 +0.00077 −0.00081 | 88.77 +0.82 −0.80 | 0.329 +0.201 −0.217 | 15.15 +0.85 −0.67 | 5.292 +0.379 −0.452 | 80 +14 −14 | ok, 55 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.15; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 122 transits folded at one period: T0 2455689.76897 ± 0.00466, P 11.1896303 ± 0.000124 d, 105 ppm in the fold.

Kepler fit: 55 of 109 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-350 b folded, Kepler](figures/Kepler-350_b_kepler_fold.svg)

## Kepler-350 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.65) | — | — | — | — | — | — | — | not run |
| Kepler | 67 | folded (SNR 25.9) | — | 0.01794 +0.00041 −0.00045 | 88.59 +0.28 −0.27 | 0.519 +0.069 −0.084 | 21.01 +1.07 −1.08 | 5.687 +0.091 −0.090 | 322 +15 −16 | ok, 66 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.65; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 77 transits folded at one period: T0 2455695.33159 ± 0.00483, P 17.8484624 ± 0.000205 d, 305 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-350 c folded, Kepler](figures/Kepler-350_c_kepler_fold.svg)

## Kepler-350 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.75) | — | — | — | — | — | — | — | not run |
| Kepler | 51 | folded (SNR 21.7) | — | 0.01700 +0.00049 −0.00057 | 88.95 +0.28 −0.24 | 0.499 +0.082 −0.116 | 27.08 +1.59 −1.46 | 6.507 +0.243 −0.122 | 289 +17 −19 | ok, 51 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.75; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 53 transits folded at one period: T0 2455696.44208 ± 0.0054, P 26.1360859 ± 0.000335 d, 277 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-350 d folded, Kepler](figures/Kepler-350_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-350 b, Kepler-350 c, Kepler-350 d subtracted; 50,039 points over 1849.77 d, white noise 5804 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 62.99672 d | 360400 | 0.401 | 79.91 | 0 | residue (0 transits with data) |
| 97.36042 d | 355700 | 0.401 | 79.78 | 0 | residue (0 transits with data) |
| 54.90565 d | 341200 | 0.401 | 77.26 | 0 | residue (0 transits with data) |
| 76.86791 d | 222200 | 0.401 | 62.51 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 24, -30.8σ; another planet's transit or a gap's edge?)) |
| 61.96112 d | 201200 | 0.401 | 59.85 | 0 | residue (0 transits with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-350 b, Kepler-350 c, Kepler-350 d subtracted; 677,985 points over 1459.46 d, white noise 189.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.75. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.123267 d | 34.83 | 8.86 | 8.834 | 406 | threshold |
| 1.041199 d | 18.01 | 10.1 | 8.475 | 1216 | alias (inconsistent depths: χ²/dof 1.2) |
| 9.369884 d | 47.98 | 7.76 | 6.573 | 133 | alias |
| 5.206017 d | 29.93 | 10.6 | 6.507 | 245 | alias |
| 6.246188 d | 34.27 | 9.85 | 6.501 | 205 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

