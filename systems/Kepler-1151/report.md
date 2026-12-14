# Kepler-1151

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63204022 | 2 | 2 min | 33,681 | 2460507 to 2460559 |
| Kepler | kplr010600955 | 17 | 29 min | 64,814 | 2454965 to 2456424 |

## Kepler-1151 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.46) | — | — | — | — | — | — | — | not run |
| Kepler | 20 | folded (SNR 17.8) | — | 0.02299 +0.00090 −0.00104 | 89.47 +0.10 −0.09 | 0.723 +0.062 −0.083 | 77.72 +7.79 −6.70 | 4.657 +0.275 −0.233 | 529 +42 −47 | ok, 20 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.46; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 22 transits folded at one period: T0 2455662.78349 ± 0.00364, P 65.6479775 ± 0.000567 d, 464 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1151 b folded, Kepler](figures/Kepler-1151_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1151 b subtracted; 33,519 points over 52.654 d, white noise 19330 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.099025 d | 4061 | 0.775 | 5.547 | 41 | candidate |
| 25.77069 d | 15060 | 1.01 | 5.217 | 3 | candidate (single event: one transit carries 73% of the SNR²) |
| 21.80591 d | 11130 | 1.22 | 5.158 | 3 | alias (single event: one transit carries 67% of the SNR²) |
| 0.5498324 d | 2737 | 0.714 | 5.135 | 83 | candidate |
| 3.202154 d | 6800 | 0.645 | 5.019 | 14 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1151 b subtracted; 64,600 points over 1459.45 d, white noise 305.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.667267 d | 91.49 | 0.796 | 5.765 | 0 |  (0 transits with data) |
| 16.17678 d | 100.7 | 2.21 | 5.684 | 81 | candidate |
| 14.00197 d | 136.1 | 1.06 | 5.527 | 14 | alias |
| 16.41389 d | 132.3 | 1.21 | 5.511 | 35 | residue |
| 24.63446 d | 119 | 2.17 | 5.487 | 56 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

