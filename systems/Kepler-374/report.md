# Kepler-374

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270863576 | 3 | 2 min | 54,882 | 2460340 to 2460559 |
| Kepler | kplr006871071 | 18 | 29 min, 59 s | 168,595 | 2454965 to 2456424 |

## Kepler-374 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 41 | not recovered (fold SNR 2.88) | — | — | — | — | — | — | — | not run |
| Kepler | 648 | folded (SNR 21.6) | — | 0.01054 +0.00037 −0.00038 | 84.86 +2.07 −1.29 | 0.446 +0.093 −0.167 | 4.98 +0.22 −0.23 | 2.668 +0.126 −0.098 | 111 +8 −8 | ok, 620 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.88; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 686 transits folded at one period: T0 2455694.44305 ± 0.00229, P 1.8978243 ± 0.0000103 d, 106 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-374 b folded, Kepler](figures/Kepler-374_b_kepler_fold.svg)

## Kepler-374 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | not recovered (fold SNR 2.6) | — | — | — | — | — | — | — | not run |
| Kepler | 374 | folded (SNR 19.3) | — | 0.01094 +0.00035 −0.00032 | 87.39 +1.53 −1.14 | 0.327 +0.124 −0.185 | 7.16 +0.30 −0.32 | 3.352 +0.090 −0.090 | 120 +8 −7 | ok, 368 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.6; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 400 transits folded at one period: T0 2455693.67963 ± 0.0028, P 3.2828072 ± 0.0000218 d, 113 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-374 c folded, Kepler](figures/Kepler-374_c_kepler_fold.svg)

## Kepler-374 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 2.7) | — | — | — | — | — | — | — | not run |
| Kepler | 245 | folded (SNR 18.9) | — | 0.01191 +0.00037 −0.00034 | 87.24 +0.86 −0.63 | 0.460 +0.079 −0.131 | 9.51 +0.51 −0.46 | 3.649 +0.105 −0.102 | 142 +9 −8 | ok, 243 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.7; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 262 transits folded at one period: T0 2455696.19851 ± 0.00314, P 5.0281784 ± 0.0000374 d, 130 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-374 d folded, Kepler](figures/Kepler-374_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-374 b, Kepler-374 c, Kepler-374 d subtracted; 54,635 points over 219.427 d, white noise 19070 ppm; periods 0.5 to 51.353 d; the periodogram's noise floor is SNR 4.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.16976 d | 2460 | 1.31 | 5.131 | 64 | candidate |
| 20.20477 d | 5599 | 3.79 | 4.89 | 4 | candidate |
| 4.164268 d | 8646 | 0.333 | 4.848 | 17 | candidate |
| 0.9292322 d | 3187 | 0.476 | 4.711 | 82 | candidate |
| 1.560649 d | 2020 | 2.25 | 4.594 | 47 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-374 b, Kepler-374 c, Kepler-374 d subtracted; 167,959 points over 1459.46 d, white noise 257.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.664606 d | 88.12 | 3.51 | 10.02 | 154 | threshold |
| 15.32925 d | 107.5 | 3.47 | 8.861 | 81 | alias |
| 30.65906 d | 209.8 | 1.39 | 7.739 | 32 | threshold |
| 11.92931 d | 70.74 | 3.45 | 6.615 | 104 | alias |
| 3.83229 d | 35.42 | 3.41 | 5.728 | 318 | alias (inconsistent depths: χ²/dof 1.3; odd/even depths differ by 8.4σ; odd/even depths differ by 7.8σ (89 and -7 ppm): an eclipsing binary at 7.6646 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

