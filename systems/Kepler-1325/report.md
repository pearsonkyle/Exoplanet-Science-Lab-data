# Kepler-1325

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164828023 | 2 | 2 min | 31,021 | 2460480 to 2460533 |
| Kepler | kplr006587105 | 13 | 29 min | 50,173 | 2454965 to 2456391 |

## Kepler-1325 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 4.62) | — | — | — | — | — | — | — | not run |
| Kepler | 29 | folded (SNR 20.4) | — | 0.02187 +0.00071 −0.00072 | 89.60 +0.21 −0.18 | 0.329 +0.135 −0.167 | 47.14 +1.75 −2.04 | 5.286 +0.164 −0.164 | 478 +31 −31 | ok, 29 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.62; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 36 transits folded at one period: T0 2455670.79433 ± 0.00458, P 33.8790893 ± 0.000377 d, 487 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1325 b folded, Kepler](figures/Kepler-1325_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1325 b subtracted; 30,795 points over 53.2487 d, white noise 23640 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.9459 d | 24570 | 0.988 | 6.46 | 2 | candidate (single event: one transit carries 52% of the SNR²) |
| 20.08562 d | 16040 | 2.12 | 6.08 | 2 | candidate (single event: one transit carries 78% of the SNR²) |
| 9.116455 d | 5947 | 4.18 | 5.959 | 6 | candidate (single event: one transit carries 57% of the SNR²) |
| 10.76603 d | 10940 | 1.56 | 5.889 | 5 | candidate (single event: one transit carries 50% of the SNR²) |
| 13.32096 d | 10510 | 2.01 | 5.867 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1325 b subtracted; 49,996 points over 1426.41 d, white noise 371.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.569693 d | 115.8 | 0.83 | 6.025 | 0 |  (0 transits with data) |
| 6.287279 d | 98.03 | 1.84 | 5.758 | 167 | candidate |
| 16.34689 d | 143.3 | 1.85 | 5.194 | 64 | alias |
| 26.04507 d | 196.3 | 1.39 | 4.919 | 36 | candidate |
| 9.948848 d | 106.3 | 1.82 | 4.863 | 102 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

