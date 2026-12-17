# Kepler-815

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48505882 | 12 | 30 min, 10 min, 2 min | 100,798 | 2458683 to 2460559 |
| Kepler | kplr010585852 | 28 | 29 min, 59 s | 860,450 | 2454954 to 2456424 |

## Kepler-815 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 35 | not recovered (fold SNR 2.47) | — | — | — | — | — | — | — | not run |
| Kepler | 130 | folded (SNR 21.4) | — | 0.01266 +0.00062 −0.00063 | 81.74 +0.78 −0.80 | 0.757 +0.039 −0.046 | 5.27 +0.25 −0.24 | 8.479 +0.419 −0.413 | 160 +16 −16 | ok, 33 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.47; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 138 transits folded at one period: T0 2455684.86683 ± 0.0076, P 8.5750831 ± 0.000154 d, 118 ppm in the fold.

Kepler fit: 33 of 129 windows fitted (one in 4), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-815 b folded, Kepler](figures/Kepler-815_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-815 b subtracted; 100,226 points over 1875.84 d, white noise 4526 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.57852 d | 152900 | 0.992 | 85.75 | 0 | residue (0 transits with data) |
| 91.12022 d | 63920 | 0.992 | 57.2 | 2 | residue (one transit deviates (epoch 11, 15.6σ; another planet's transit or a gap's edge?)) |
| 75.10736 d | 77260 | 1.39 | 56.47 | 1 | residue (1 transit with data) |
| 70.86545 d | 69560 | 0.992 | 54.64 | 1 | residue (1 transit with data) |
| 97.4402 d | 68940 | 0.992 | 54.37 | 1 | residue (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-815 b subtracted; 857,900 points over 1470.43 d, white noise 604.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.82. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.713379 d | 34.34 | 3.13 | 5.237 | 231 | alias |
| 2.098476 d | 26.85 | 2.08 | 5.015 | 512 | candidate |
| 6.195548 d | 26.11 | 6.28 | 4.847 | 172 | candidate |
| 2.401945 d | 29.67 | 1.53 | 4.571 | 438 | alias |
| 1.049267 d | 14.76 | 2.7 | 4.405 | 1029 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

