# Kepler-1425

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271347291 | 10 | 30 min, 10 min, 2 min | 91,968 | 2458683 to 2460559 |
| Kepler | kplr007455981 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1425 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 2.6) | — | — | — | — | — | — | — | not run |
| Kepler | 93 | folded (SNR 9.95) | — | 0.00717 +0.00040 −0.00041 | 87.97 +0.66 −0.45 | 0.528 +0.096 −0.163 | 14.81 +0.72 −0.62 | 6.367 +0.536 −0.350 | 51 +6 −6 | ok, 93 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.6; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 100 transits folded at one period: T0 2455691.17030 ± 0.00654, P 14.4538981 ± 0.000224 d, 46.8 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1425 b folded, Kepler](figures/Kepler-1425_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1425 b subtracted; 91,570 points over 1875.84 d, white noise 5132 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.98. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.23575 d | 83540 | 0.266 | 20.74 | 0 |  (0 transits with data) |
| 68.86476 d | 71640 | 0.266 | 19.31 | 0 |  (0 transits with data) |
| 93.67568 d | 67910 | 0.266 | 18.78 | 0 |  (0 transits with data) |
| 92.42366 d | 47700 | 0.266 | 17.48 | 1 |  (1 transit with data) |
| 61.61577 d | 47700 | 0.266 | 17.48 | 1 |  (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1425 b subtracted; 64,570 points over 1459.45 d, white noise 142.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 42.79127 d | 103.6 | 1.52 | 6.376 | 32 | candidate |
| 13.40951 d | 60.22 | 1.03 | 5.41 | 10 | candidate |
| 10.00546 d | 35.37 | 2.13 | 5.301 | 135 | candidate |
| 4.653538 d | 25.52 | 1.88 | 5.242 | 285 | candidate |
| 0.9611376 d | 25.16 | 0.399 | 5.223 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

