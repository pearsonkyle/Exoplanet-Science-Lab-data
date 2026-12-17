# Kepler-293

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158216544 | 2 | 2 min | 30,206 | 2460480 to 2460533 |
| Kepler | kplr006932987 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-293 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.72) | — | — | — | — | — | — | — | not run |
| Kepler | 72 | folded (SNR 43.3) | — | 0.02700 +0.00042 −0.00041 | 89.83 +0.12 −0.17 | 0.099 +0.097 −0.067 | 33.20 +0.48 −0.61 | 4.514 +0.059 −0.050 | 729 +23 −22 | ok, 72 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.72; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 76 transits folded at one period: T0 2455690.92924 ± 0.00393, P 19.2539136 ± 0.00018 d, 761 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-293 b folded, Kepler](figures/Kepler-293_b_kepler_fold.svg)

## Kepler-293 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 3.11) | — | — | — | — | — | — | — | not run |
| Kepler | 24 | folded (SNR 27.3) | — | 0.03288 +0.00088 −0.00092 | 89.37 +0.05 −0.05 | 0.777 +0.027 −0.033 | 70.71 +3.31 −2.88 | 3.978 +0.121 −0.108 | 1081 +59 −59 | ok, 23 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.11; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 27 transits folded at one period: T0 2455709.39173 ± 0.00328, P 54.1558417 ± 0.000422 d, 918 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-293 c folded, Kepler](figures/Kepler-293_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-293 b, Kepler-293 c subtracted; 30,001 points over 53.2488 d, white noise 28310 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.86779 d | 16310 | 1.71 | 5.817 | 3 | residue |
| 4.222736 d | 11590 | 0.723 | 5.448 | 11 | candidate |
| 4.619417 d | 12410 | 0.806 | 5.402 | 9 | candidate |
| 2.171518 d | 5047 | 2.13 | 5.327 | 20 | candidate |
| 13.01152 d | 17900 | 1.05 | 5.322 | 3 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-293 b, Kepler-293 c subtracted; 64,593 points over 1459.39 d, white noise 396.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.66058 d | 265 | 4.48 | 6.209 | 13 | candidate (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 8, 6.7σ; another planet's transit or a gap's edge?)) |
| 10.52912 d | 140.4 | 1.53 | 5.891 | 115 | candidate |
| 4.30723 d | 103.5 | 1.05 | 5.829 | 40 | candidate |
| 7.270581 d | 105.5 | 1.72 | 5.767 | 180 | candidate |
| 13.97537 d | 148 | 1.68 | 5.723 | 91 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

