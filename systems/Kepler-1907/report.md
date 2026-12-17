# Kepler-1907

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123130285 | 11 | 30 min, 10 min, 2 min | 97,867 | 2458683 to 2460559 |
| Kepler | kplr010252275 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1907 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 47 | not recovered (fold SNR 1.72) | — | — | — | — | — | — | — | not run |
| Kepler | 233 | folded (SNR 10.7) | — | 0.00875 +0.00231 −0.00160 | 88.14 +1.21 −0.81 | 0.602 +0.253 −0.389 | 18.43 +0.89 −0.85 | 1.913 +0.386 −0.656 | 77 +46 −25 | ok, 44 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.72; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 256 transits folded at one period: T0 2455693.49479 ± 0.00196, P 5.6524625 ± 0.0000263 d, 90 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1907 b folded, Kepler](figures/Kepler-1907_b_kepler_fold.svg)

## Kepler-1907 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 1.37) | — | — | — | — | — | — | — | not run |
| Kepler | 92 | folded (SNR 12.8) | — | 0.02094 +0.00034 −0.00013 | 88.36 +0.08 −0.07 | 0.916 +0.011 −0.011 | 32.08 +1.65 −1.21 | 1.593 +0.087 −0.097 | 438 +14 −5 | ok, 91 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.37; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 98 transits folded at one period: T0 2455689.42718 ± 0.00184, P 14.8639440 ± 0.0000648 d, 167 ppm in the fold.

Kepler fit: rprs sits at the edge of its prior.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1907 c folded, Kepler](figures/Kepler-1907_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1907 b, Kepler-1907 c subtracted; 97,304 points over 1875.84 d, white noise 5963 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.82. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.56873 d | 5066 | 3.44 | 6.879 | 3 | candidate (single event: one transit carries 54% of the SNR²) |
| 85.76545 d | 4964 | 1.76 | 6.327 | 3 | candidate |
| 47.50955 d | 5482 | 2.87 | 6.221 | 3 | candidate |
| 93.39947 d | 4714 | 1.91 | 6.217 | 3 | candidate (single event: one transit carries 62% of the SNR²) |
| 62.26631 d | 4714 | 1.91 | 6.217 | 3 | alias (single event: one transit carries 62% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1907 b, Kepler-1907 c subtracted; 64,559 points over 1459.45 d, white noise 209.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.45. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.79635 d | 88.06 | 2.53 | 6.798 | 77 | candidate |
| 11.45269 d | 70.54 | 2.4 | 6.502 | 114 | candidate (one transit deviates (epoch 96, 5.6σ; another planet's transit or a gap's edge?)) |
| 3.069363 d | 47.6 | 1.16 | 5.84 | 152 | candidate |
| 5.634446 d | 31.51 | 4.12 | 5.625 | 236 | residue (one transit deviates (epoch 138, 4.5σ; another planet's transit or a gap's edge?)) |
| 4.151507 d | 53.04 | 1.09 | 5.482 | 73 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

