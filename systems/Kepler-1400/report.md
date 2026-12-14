# Kepler-1400

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158212755 | 2 | 2 min | 29,599 | 2460480 to 2460559 |
| Kepler | kplr009076971 | 14 | 29 min | 54,964 | 2455185 to 2456424 |

## Kepler-1400 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.24) | — | — | — | — | — | — | — | not run |
| Kepler | 123 | folded (SNR 12) | — | 0.01658 +0.00064 −0.00076 | 89.63 +0.26 −0.36 | 0.157 +0.147 −0.110 | 23.82 +0.96 −0.85 | 2.891 +0.127 −0.125 | 275 +22 −25 | ok, 123 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.24; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 135 transits folded at one period: T0 2455801.90511 ± 0.00238, P 9.0668024 ± 0.0000603 d, 281 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1400 b folded, Kepler](figures/Kepler-1400_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1400 b subtracted; 29,439 points over 79.3178 d, white noise 38710 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.034028 d | 14820 | 0.472 | 5.919 | 21 | candidate |
| 0.5083988 d | 6663 | 0.562 | 5.659 | 80 | candidate |
| 0.5218923 d | 10010 | 0.255 | 5.559 | 76 | candidate |
| 1.01688 d | 8170 | 0.703 | 5.556 | 41 | alias |
| 1.93703 d | 12580 | 0.554 | 5.42 | 21 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1400 b subtracted; 54,782 points over 1238.54 d, white noise 537.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.03622 d | 247.3 | 1.98 | 6.449 | 64 | alias |
| 92.79347 d | 311.8 | 4.96 | 5.982 | 13 | candidate (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 8, 6.4σ; another planet's transit or a gap's edge?)) |
| 5.049673 d | 184.7 | 0.829 | 5.623 | 0 |  (0 transits with data) |
| 0.7065385 d | 72.33 | 0.71 | 5.544 | 0 |  (0 transits with data) |
| 8.59627 d | 146.1 | 1.9 | 5.297 | 128 | unstable |

![Periodogram, Kepler](figures/residual_kepler.svg)

