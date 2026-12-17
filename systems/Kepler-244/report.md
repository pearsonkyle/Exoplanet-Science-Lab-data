# Kepler-244

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158426969 | 2 | 2 min | 30,168 | 2460480 to 2460533 |
| Kepler | kplr006849310 | 24 | 29 min, 59 s | 683,975 | 2455003 to 2456424 |

## Kepler-244 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 3.76) | — | — | — | — | — | — | — | not run |
| Kepler | 242 | folded (SNR 68.3) | — | 0.02964 +0.00047 −0.00051 | 89.10 +0.60 −0.71 | 0.190 +0.137 −0.126 | 11.93 +0.25 −0.39 | 2.789 +0.034 −0.033 | 878 +28 −30 | ok, 119 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.76; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 264 transits folded at one period: T0 2455713.70925 ± 0.00237, P 4.3117805 ± 0.000025 d, 935 ppm in the fold.

Kepler fit: 119 of 238 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-244 b folded, Kepler](figures/Kepler-244_b_kepler_fold.svg)

## Kepler-244 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 1.96) | — | — | — | — | — | — | — | not run |
| Kepler | 110 | folded (SNR 19.1) | — | 0.02705 +0.00192 −0.00154 | 87.49 +0.13 −0.14 | 0.913 +0.014 −0.016 | 20.81 +0.94 −0.87 | 1.692 +0.088 −0.088 | 731 +107 −81 | ok, 47 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.96; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 118 transits folded at one period: T0 2455713.05919 ± 0.00139, P 9.7674166 ± 0.0000332 d, 502 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-244 c folded, Kepler](figures/Kepler-244_c_kepler_fold.svg)

## Kepler-244 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.7) | — | — | — | — | — | — | — | not run |
| Kepler | 55 | folded (SNR 25.8) | — | 0.02383 +0.00062 −0.00060 | 89.58 +0.27 −0.25 | 0.244 +0.133 −0.158 | 33.62 +1.02 −1.21 | 4.511 +0.093 −0.093 | 568 +30 −28 | ok, 55 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.7; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 60 transits folded at one period: T0 2455722.85338 ± 0.00371, P 20.0505142 ± 0.000182 d, 594 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-244 d folded, Kepler](figures/Kepler-244_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-244 b, Kepler-244 c, Kepler-244 d subtracted; 29,964 points over 53.2489 d, white noise 37580 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.3215 d | 14890 | 5.43 | 6.713 | 3 | residue (single event: one transit carries 58% of the SNR²) |
| 4.613011 d | 6537 | 4.5 | 5.573 | 11 | unstable |
| 1.840537 d | 6138 | 2.33 | 5.508 | 22 | candidate (one transit deviates (epoch 6, 3.0σ; another planet's transit or a gap's edge?)) |
| 4.901988 d | 9615 | 1.84 | 5.491 | 11 | alias |
| 5.191644 d | 18370 | 0.648 | 5.429 | 8 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-244 b, Kepler-244 c, Kepler-244 d subtracted; 682,119 points over 1421.21 d, white noise 492.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 56.95346 d | 469.1 | 1.44 | 6.922 | 18 | candidate |
| 79.01997 d | 445.2 | 1.81 | 6.454 | 14 | candidate |
| 4.463182 d | 162.9 | 0.668 | 5.816 | 98 | unstable (one transit deviates (epoch 243, 4.5σ; another planet's transit or a gap's edge?)) |
| 3.063425 d | 143.5 | 0.542 | 5.644 | 149 | alias |
| 3.431011 d | 140 | 0.638 | 5.568 | 129 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

