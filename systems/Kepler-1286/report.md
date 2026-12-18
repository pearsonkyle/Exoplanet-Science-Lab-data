# Kepler-1286

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 351766517 | 2 | 2 min | 30,438 | 2460313 to 2460506 |
| Kepler | kplr008004903 | 9 | 29 min | 31,074 | 2454965 to 2456424 |

## Kepler-1286 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.97) | — | — | — | — | — | — | — | not run |
| Kepler | 58 | folded (SNR 12.6) | — | 0.01800 +0.00070 −0.00073 | 89.17 +0.55 −0.56 | 0.267 +0.159 −0.178 | 18.17 +0.75 −0.80 | 4.612 +0.167 −0.174 | 324 +26 −26 | ok, 57 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.97; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 64 transits folded at one period: T0 2455690.15322 ± 0.00329, P 11.2537432 ± 0.0000879 d, 339 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1286 b folded, Kepler](figures/Kepler-1286_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1286 b subtracted; 30,238 points over 193.437 d, white noise 23680 ppm; periods 0.5 to 32.43 d; the periodogram's noise floor is SNR 3.93. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.16459 d | 14940 | 1.74 | 5.774 | 2 | candidate (single event: one transit carries 60% of the SNR²) |
| 5.474965 d | 4187 | 5.22 | 5.386 | 9 | candidate |
| 8.582186 d | 8622 | 1.98 | 5.02 | 5 | candidate (single event: one transit carries 55% of the SNR²) |
| 2.208135 d | 4502 | 1.83 | 4.875 | 20 | candidate |
| 9.331476 d | 11950 | 1.05 | 4.83 | 5 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1286 b subtracted; 30,967 points over 1459.45 d, white noise 508.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.94233 d | 357 | 1.1 | 6.27 | 12 | candidate |
| 11.5607 d | 297.5 | 1.19 | 6.013 | 21 | unstable |
| 3.853574 d | 177.8 | 1.01 | 5.698 | 9 | candidate |
| 94.82313 d | 765.5 | 1.11 | 5.606 | 2 | candidate |
| 1.464062 d | 176.3 | 0.355 | 5.559 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

