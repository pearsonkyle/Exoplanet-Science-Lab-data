# Kepler-1693

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 406948151 | 3 | 2 min | 46,604 | 2460480 to 2460559 |
| Kepler | kplr010793172 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1693 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.53) | — | — | — | — | — | — | — | not run |
| Kepler | 110 | folded (SNR 11.9) | — | 0.01162 +0.00055 −0.00049 | 89.35 +0.43 −0.36 | 0.282 +0.150 −0.184 | 24.75 +1.09 −1.12 | 3.592 +0.169 −0.163 | 135 +13 −11 | ok, 108 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.53; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 120 transits folded at one period: T0 2455689.94333 ± 0.00291, P 12.0999058 ± 0.0000835 d, 131 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1693 b folded, Kepler](figures/Kepler-1693_b_kepler_fold.svg)

## Kepler-1693 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 3.07) | — | — | — | — | — | — | — | not run |
| Kepler | 256 | folded (SNR 11.3) | — | 0.00961 +0.00042 −0.00039 | 89.33 +0.47 −0.63 | 0.161 +0.153 −0.114 | 13.87 +0.60 −0.52 | 2.911 +0.126 −0.124 | 92 +8 −7 | ok, 250 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.07; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 269 transits folded at one period: T0 2455691.75080 ± 0.00272, P 5.3637639 ± 0.0000347 d, 86.2 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1693 c folded, Kepler](figures/Kepler-1693_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1693 b, Kepler-1693 c subtracted; 46,345 points over 79.3182 d, white noise 15540 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.060762 d | 6405 | 0.444 | 5.371 | 18 | alias |
| 30.42983 d | 5295 | 3.27 | 4.976 | 3 | candidate |
| 3.281681 d | 3428 | 1.21 | 4.9 | 19 | alias |
| 1.366416 d | 3324 | 0.49 | 4.741 | 47 | candidate |
| 2.732475 d | 4186 | 0.617 | 4.716 | 23 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1693 b, Kepler-1693 c subtracted; 64,564 points over 1459.45 d, white noise 262.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.978823 d | 61.95 | 2.77 | 6.275 | 162 | alias |
| 15.95794 d | 84.2 | 2.51 | 5.869 | 85 | alias |
| 23.93673 d | 100.5 | 2.76 | 5.804 | 53 | alias |
| 0.700479 d | 48.04 | 0.308 | 5.593 | 0 |  (0 transits with data) |
| 2.918373 d | 69.35 | 0.573 | 5.372 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

