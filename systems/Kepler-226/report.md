# Kepler-226

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63204017 | 2 | 2 min | 33,678 | 2460507 to 2460559 |
| Kepler | kplr010601284 | 27 | 29 min, 59 s | 680,369 | 2454965 to 2456424 |

## Kepler-226 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 3.44) | — | — | — | — | — | — | — | not run |
| Kepler | 319 | folded (SNR 23.2) | — | 0.01709 +0.00055 −0.00049 | 89.33 +0.48 −0.66 | 0.128 +0.124 −0.090 | 11.02 +0.35 −0.39 | 2.743 +0.096 −0.082 | 292 +19 −16 | ok, 152 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.44; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 340 transits folded at one period: T0 2455694.23854 ± 0.00219, P 3.9410431 ± 0.0000205 d, 273 ppm in the fold.

Kepler fit: 152 of 303 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-226 b folded, Kepler](figures/Kepler-226_b_kepler_fold.svg)

## Kepler-226 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 4.26) | — | — | — | — | — | — | — | not run |
| Kepler | 230 | folded (SNR 50.4) | — | 0.02536 +0.00047 −0.00049 | 89.39 +0.42 −0.57 | 0.147 +0.133 −0.100 | 13.88 +0.29 −0.36 | 2.972 +0.048 −0.051 | 643 +24 −25 | ok, 116 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.26; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 253 transits folded at one period: T0 2455694.89827 ± 0.00258, P 5.3495679 ± 0.0000327 d, 645 ppm in the fold.

Kepler fit: 116 of 231 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-226 c folded, Kepler](figures/Kepler-226_c_kepler_fold.svg)

## Kepler-226 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.74) | — | — | — | — | — | — | — | not run |
| Kepler | 150 | folded (SNR 11) | — | 0.01239 +0.00084 −0.00083 | 89.35 +0.45 −0.64 | 0.206 +0.205 −0.144 | 18.39 +0.89 −0.69 | 3.296 +0.166 −0.221 | 153 +22 −20 | ok, 75 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.74; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 168 transits folded at one period: T0 2455695.61502 ± 0.00337, P 8.1090347 ± 0.0000649 d, 159 ppm in the fold.

Kepler fit: 75 of 150 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-226 d folded, Kepler](figures/Kepler-226_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-226 b, Kepler-226 c, Kepler-226 d subtracted; 33,516 points over 52.654 d, white noise 25440 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5156253 d | 6619 | 0.184 | 5.304 | 92 | candidate |
| 0.6618388 d | 5486 | 0.331 | 5.08 | 68 | candidate |
| 1.93127 d | 6549 | 0.626 | 5.049 | 25 | candidate |
| 1.248901 d | 5500 | 0.543 | 4.934 | 39 | candidate |
| 1.150653 d | 4697 | 0.731 | 4.932 | 40 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-226 b, Kepler-226 c, Kepler-226 d subtracted; 678,501 points over 1459.46 d, white noise 454.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.19503 d | 206.2 | 7.31 | 6.552 | 15 | alias (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 1, 6.9σ; another planet's transit or a gap's edge?)) |
| 1.697759 d | 159.3 | 0.21 | 5.95 | 260 | alias |
| 4.907442 d | 79.81 | 1.85 | 5.246 | 256 | alias |
| 0.6785017 d | 54.27 | 0.526 | 5.071 | 646 | alias |
| 1.866764 d | 96.74 | 0.456 | 5.065 | 232 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

