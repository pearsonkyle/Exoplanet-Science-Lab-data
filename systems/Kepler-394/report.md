# Kepler-394

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27777414 | 4 | 2 min | 67,583 | 2460368 to 2460584 |
| Kepler | kplr012120307 | 27 | 29 min, 59 s | 680,369 | 2454965 to 2456424 |

## Kepler-394 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 2.79) | — | — | — | — | — | — | — | not run |
| Kepler | 154 | folded (SNR 13.4) | — | 0.01233 +0.00067 −0.00070 | 89.27 +0.49 −0.62 | 0.206 +0.166 −0.136 | 16.09 +0.68 −0.60 | 3.718 +0.178 −0.170 | 152 +17 −17 | ok, 77 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.79; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 169 transits folded at one period: T0 2455692.16870 ± 0.00319, P 8.0050778 ± 0.0000607 d, 154 ppm in the fold.

Kepler fit: 77 of 154 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-394 b folded, Kepler](figures/Kepler-394_b_kepler_fold.svg)

## Kepler-394 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.25) | — | — | — | — | — | — | — | not run |
| Kepler | 102 | folded (SNR 11.6) | — | 0.01352 +0.00058 −0.00061 | 88.80 +0.44 −0.31 | 0.458 +0.098 −0.154 | 21.81 +0.98 −1.07 | 3.841 +0.160 −0.160 | 183 +16 −16 | ok, 102 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.25; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 113 transits folded at one period: T0 2455688.61587 ± 0.00333, P 12.1305909 ± 0.0000959 d, 165 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-394 c folded, Kepler](figures/Kepler-394_c_kepler_fold.svg)

## Kepler-394 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 2.93) | — | — | — | — | — | — | — | not run |
| Kepler | 225 | folded (SNR 12.2) | — | 0.01208 +0.00083 −0.00079 | 87.59 +0.81 −0.62 | 0.546 +0.124 −0.177 | 12.98 +0.59 −0.60 | 2.829 +0.238 −0.283 | 146 +21 −18 | ok, 112 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.93; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 240 transits folded at one period: T0 2455694.58164 ± 0.00256, P 5.6135913 ± 0.0000341 d, 130 ppm in the fold.

Kepler fit: 112 of 223 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-394 d folded, Kepler](figures/Kepler-394_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-394 b, Kepler-394 c, Kepler-394 d subtracted; 67,256 points over 216.64 d, white noise 19290 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 4.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.098806 d | 12390 | 0.456 | 7.325 | 13 | candidate |
| 1.072078 d | 3447 | 0.473 | 5.487 | 90 | candidate |
| 9.599223 d | 5916 | 1.35 | 5.476 | 11 | candidate |
| 2.161018 d | 6180 | 0.295 | 5.443 | 44 | candidate |
| 0.872105 d | 2906 | 0.522 | 5.251 | 105 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-394 b, Kepler-394 c, Kepler-394 d subtracted; 678,396 points over 1459.46 d, white noise 378.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.81929 d | 195.5 | 1.07 | 6.042 | 35 | candidate (one transit deviates (epoch 81, 4.9σ; another planet's transit or a gap's edge?)) |
| 4.831516 d | 83.25 | 1.22 | 5.38 | 171 | alias |
| 4.434959 d | 79.39 | 1.13 | 5.138 | 151 | candidate |
| 4.156556 d | 90.8 | 0.797 | 5.13 | 108 | candidate |
| 2.157604 d | 69.49 | 0.697 | 5.072 | 208 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

