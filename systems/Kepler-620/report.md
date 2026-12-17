# Kepler-620

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 350737935 | 5 | 2 min | 81,658 | 2460368 to 2460584 |
| Kepler | kplr012459913 | 17 | 29 min | 64,796 | 2454965 to 2456424 |

## Kepler-620 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 3.02) | — | — | — | — | — | — | — | not run |
| Kepler | 105 | folded (SNR 33.3) | — | 0.01899 +0.00043 −0.00049 | 89.03 +0.59 −0.53 | 0.312 +0.145 −0.185 | 18.46 +0.82 −1.04 | 5.165 +0.119 −0.113 | 361 +16 −18 | ok, 102 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.02; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 113 transits folded at one period: T0 2455694.70973 ± 0.00441, P 12.9138780 ± 0.000135 d, 376 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-620 b folded, Kepler](figures/Kepler-620_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-620 b subtracted; 81,208 points over 216.64 d, white noise 20480 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 53.28356 d | 12950 | 4.42 | 8.07 | 2 | candidate (single event: one transit carries 85% of the SNR²) |
| 13.63033 d | 5021 | 5.05 | 7.148 | 7 | unstable (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 10, 3.6σ; another planet's transit or a gap's edge?)) |
| 11.54881 d | 6104 | 1.68 | 5.71 | 9 | alias (single event: one transit carries 63% of the SNR²) |
| 9.586983 d | 4430 | 2.01 | 5.567 | 14 | candidate (single event: one transit carries 51% of the SNR²) |
| 10.66094 d | 2959 | 5.27 | 5.38 | 11 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 12, 5.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-620 b subtracted; 64,593 points over 1459.45 d, white noise 320.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.2525 d | 130.1 | 1.09 | 5.69 | 29 | candidate |
| 1.791445 d | 65.42 | 0.595 | 5.293 | 0 |  (0 transits with data) |
| 12.03994 d | 102.2 | 1.61 | 5.226 | 105 | unstable |
| 8.414565 d | 108.8 | 0.979 | 5.196 | 0 |  (0 transits with data) |
| 8.983156 d | 96.26 | 1.3 | 5.063 | 91 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

