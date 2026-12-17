# Kepler-524

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27914389 | 12 | 30 min, 10 min, 3 min, 2 min | 126,117 | 2458683 to 2460584 |
| Kepler | kplr011361646 | 18 | 29 min, 59 s | 221,464 | 2454965 to 2456424 |

## Kepler-524 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 36 | not recovered (fold SNR 2.58) | — | — | — | — | — | — | — | not run |
| Kepler | 153 | folded (SNR 39.3) | — | 0.01493 +0.00026 −0.00029 | 88.47 +0.84 −0.68 | 0.298 +0.113 −0.160 | 11.16 +0.38 −0.50 | 5.295 +0.092 −0.065 | 223 +8 −9 | ok, 152 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.58; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 164 transits folded at one period: T0 2455693.30755 ± 0.00465, P 7.9741750 ± 0.0000881 d, 211 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-524 b folded, Kepler](figures/Kepler-524_b_kepler_fold.svg)

## Kepler-524 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 159 | not recovered (fold SNR 2.51) | — | — | — | — | — | — | — | not run |
| Kepler | 635 | folded (SNR 14.1) | — | 0.00663 +0.00036 −0.00039 | 86.36 +2.31 −2.30 | 0.270 +0.158 −0.172 | 4.22 +0.15 −0.16 | 3.319 +0.130 −0.135 | 44 +5 −5 | ok, 311 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.51; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 678 transits folded at one period: T0 2455694.24334 ± 0.00294, P 1.8889822 ± 0.0000132 d, 46.1 ppm in the fold.

Kepler fit: 311 of 622 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-524 c folded, Kepler](figures/Kepler-524_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-524 b, Kepler-524 c subtracted; 125,473 points over 1900.97 d, white noise 8092 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11. Listed: 81.7808 d (131300 ppm, SNR 34.03, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.96843 d | 382700 | 0.338 | 48.72 | 1 | threshold (1 transit with data) |
| 97.0177 d | 332600 | 0.338 | 45.52 | 0 | threshold (0 transits with data) |
| 95.82659 d | 163500 | 0.338 | 38.48 | 1 | threshold (1 transit with data) |
| 89.09573 d | 202200 | 0.473 | 35.2 | 0 | threshold (0 transits with data) |
| 83.98619 d | 87100 | 0.338 | 34.42 | 1 | threshold (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-524 b, Kepler-524 c subtracted; 220,878 points over 1459.45 d, white noise 193.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.771835 d | 81.83 | 1.04 | 6.107 | 23 | alias |
| 4.574419 d | 57.78 | 0.875 | 5.711 | 25 | alias |
| 0.6553636 d | 37.06 | 0.3 | 5.682 | 176 | alias |
| 1.751909 d | 52.67 | 0.379 | 5.525 | 65 | alias |
| 3.257254 d | 39.96 | 1.13 | 5.38 | 133 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

