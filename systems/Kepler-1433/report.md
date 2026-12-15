# Kepler-1433

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 399951196 | 3 | 2 min | 45,995 | 2460480 to 2460559 |
| Kepler | kplr011499192 | 14 | 29 min | 51,501 | 2454965 to 2456424 |

## Kepler-1433 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 2.76) | — | — | — | — | — | — | — | not run |
| Kepler | 262 | folded (SNR 12.9) | — | 0.01182 +0.00078 −0.00067 | 86.60 +1.97 −1.74 | 0.611 +0.151 −0.303 | 10.29 +1.89 −1.82 | 2.476 +0.131 −0.109 | 140 +19 −15 | ok, 254 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.76; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 276 transits folded at one period: T0 2455694.45784 ± 0.00198, P 4.1359626 ± 0.0000195 d, 128 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1433 b folded, Kepler](figures/Kepler-1433_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1433 b subtracted; 45,730 points over 79.318 d, white noise 24330 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.10326 d | 11870 | 1.06 | 5.678 | 6 | candidate |
| 3.45202 d | 3325 | 4.01 | 5.419 | 18 | candidate |
| 1.11205 d | 5055 | 0.541 | 5.319 | 55 | candidate |
| 0.691989 d | 3631 | 0.553 | 5.036 | 94 | candidate |
| 2.077742 d | 5361 | 0.781 | 4.968 | 29 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1433 b subtracted; 51,301 points over 1459.45 d, white noise 303.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.8966 d | 383.1 | 1.45 | 6.383 | 8 | candidate |
| 86.33336 d | 231.4 | 3.19 | 6.008 | 12 | alias (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 4, 5.1σ; another planet's transit or a gap's edge?)) |
| 3.726799 d | 119.3 | 0.465 | 5.664 | 0 |  (0 transits with data) |
| 4.752278 d | 95.76 | 0.871 | 5.523 | 0 |  (0 transits with data) |
| 2.029445 d | 82.19 | 0.498 | 5.423 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

