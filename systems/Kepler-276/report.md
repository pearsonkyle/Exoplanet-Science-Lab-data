# Kepler-276

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138213510 | 3 | 2 min | 55,331 | 2460313 to 2460559 |
| Kepler | kplr003962243 | 25 | 29 min, 59 s | 677,777 | 2454965 to 2456424 |

## Kepler-276 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.11) | — | — | — | — | — | — | — | not run |
| Kepler | 73 | folded (SNR 18.3) | — | 0.02291 +0.00070 −0.00066 | 88.83 +0.19 −0.20 | 0.562 +0.067 −0.072 | 27.44 +1.33 −1.34 | 3.358 +0.080 −0.082 | 525 +33 −30 | ok, 73 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.11; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 86 transits folded at one period: T0 2455696.45016 ± 0.00292, P 14.1284674 ± 0.0000978 d, 480 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-276 b folded, Kepler](figures/Kepler-276_b_kepler_fold.svg)

## Kepler-276 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.94) | — | — | — | — | — | — | — | not run |
| Kepler | 31 | folded (SNR 18.8) | — | 0.02534 +0.00076 −0.00076 | 89.78 +0.15 −0.20 | 0.178 +0.147 −0.121 | 45.84 +1.45 −1.52 | 5.322 +0.155 −0.161 | 642 +39 −38 | ok, 31 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.94; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 39 transits folded at one period: T0 2455694.65861 ± 0.00443, P 31.8844846 ± 0.000335 d, 633 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-276 c folded, Kepler](figures/Kepler-276_c_kepler_fold.svg)

## Kepler-276 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.81) | — | — | — | — | — | — | — | not run |
| Kepler | 21 | folded (SNR 10.1) | — | 0.02284 +0.00137 −0.00144 | 89.34 +0.09 −0.07 | 0.724 +0.052 −0.082 | 62.42 +3.08 −2.70 | 4.277 +0.410 −0.236 | 522 +64 −64 | ok, 21 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.81; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 28 transits folded at one period: T0 2455686.19150 ± 0.00377, P 48.6487732 ± 0.000435 d, 475 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-276 d folded, Kepler](figures/Kepler-276_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-276 b, Kepler-276 c, Kepler-276 d subtracted; 55,099 points over 246.345 d, white noise 51450 ppm; periods 0.5 to 53.093 d; the periodogram's noise floor is SNR 4.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.097503 d | 12330 | 0.398 | 6.224 | 69 | candidate |
| 1.68291 d | 12110 | 0.517 | 5.66 | 46 | candidate |
| 0.6414514 d | 8217 | 0.431 | 5.646 | 119 | candidate |
| 3.116173 d | 14080 | 0.632 | 5.255 | 24 | candidate |
| 1.24462 d | 8536 | 0.643 | 5.238 | 64 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-276 b, Kepler-276 c, Kepler-276 d subtracted; 675,948 points over 1459.46 d, white noise 605.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.44451 d | 513.5 | 2.1 | 6.005 | 11 | candidate |
| 9.89668 d | 173.6 | 1.56 | 5.491 | 107 | alias |
| 11.56768 d | 179.2 | 1.65 | 5.485 | 96 | unstable |
| 2.469669 d | 108.9 | 0.988 | 5.469 | 184 | candidate |
| 1.862851 d | 109.2 | 0.733 | 5.445 | 240 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

