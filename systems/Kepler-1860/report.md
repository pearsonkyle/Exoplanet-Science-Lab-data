# Kepler-1860

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27082724 | 12 | 30 min, 10 min, 3 min, 2 min | 112,212 | 2458683 to 2460584 |
| Kepler | kplr011818872 | 18 | 29 min | 65,263 | 2454954 to 2456424 |

## Kepler-1860 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | not recovered (fold SNR 2.47) | — | — | — | — | — | — | — | not run |
| Kepler | 109 | folded (SNR 11.4) | — | 0.00897 +0.00055 −0.00047 | 88.81 +0.34 −0.31 | 0.504 +0.130 −0.129 | 24.53 +1.01 −0.96 | 3.495 +0.176 −0.368 | 80 +10 −8 | ok, 108 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.47; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 116 transits folded at one period: T0 2455695.04235 ± 0.00286, P 12.7370134 ± 0.0000857 d, 79.7 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1860 b folded, Kepler](figures/Kepler-1860_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1860 b subtracted; 111,613 points over 1900.97 d, white noise 4812 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.01. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 69.98907 d | 2523 | 3.92 | 6.652 | 5 | candidate |
| 88.00657 d | 3359 | 1.83 | 6.393 | 5 | candidate |
| 60.80926 d | 3258 | 1.83 | 6.129 | 5 | candidate |
| 85.49516 d | 3689 | 2 | 6.03 | 4 | candidate (single event: one transit carries 51% of the SNR²) |
| 10.24669 d | 1372 | 1.41 | 5.313 | 27 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1860 b subtracted; 65,014 points over 1470.42 d, white noise 148.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.49481 d | 96.02 | 1.41 | 6.542 | 46 | alias (one transit deviates (epoch 4, 4.6σ; another planet's transit or a gap's edge?)) |
| 86.09669 d | 91.6 | 4.85 | 6.324 | 16 | candidate (inconsistent depths: χ²/dof 4.9) |
| 3.494643 d | 73.07 | 0.317 | 6.267 | 0 |  (0 transits with data) |
| 11.65235 d | 91.63 | 0.656 | 6.251 | 0 |  (0 transits with data) |
| 2.605631 d | 52.24 | 0.397 | 5.863 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

