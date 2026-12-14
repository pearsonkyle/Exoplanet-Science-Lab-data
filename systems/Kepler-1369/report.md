# Kepler-1369

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120686458 | 2 | 2 min | 32,470 | 2460480 to 2460533 |
| Kepler | kplr005688910 | 7 | 29 min | 25,547 | 2454965 to 2456391 |

## Kepler-1369 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.47) | — | — | — | — | — | — | — | not run |
| Kepler | 21 | folded (SNR 15.6) | — | 0.02303 +0.00096 −0.00091 | 89.43 +0.34 −0.24 | 0.361 +0.135 −0.214 | 36.63 +1.80 −1.74 | 5.098 +0.275 −0.158 | 530 +45 −41 | ok, 21 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.47; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 24 transits folded at one period: T0 2455674.86181 ± 0.00427, P 25.8730014 ± 0.000268 d, 534 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1369 b folded, Kepler](figures/Kepler-1369_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1369 b subtracted; 32,246 points over 53.2487 d, white noise 30620 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.206675 d | 8603 | 1.01 | 5.658 | 21 | candidate |
| 12.82303 d | 25380 | 0.739 | 5.431 | 3 | alias (single event: one transit carries 58% of the SNR²) |
| 4.414262 d | 11570 | 0.911 | 5.17 | 11 | alias |
| 6.616558 d | 14230 | 0.78 | 5.052 | 8 | alias |
| 13.57462 d | 9902 | 4.36 | 4.922 | 3 | candidate (single event: one transit carries 75% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1369 b subtracted; 25,448 points over 1426.41 d, white noise 434 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.72153 d | 276.5 | 1.25 | 5.484 | 18 | candidate |
| 74.42736 d | 553.7 | 1.77 | 5.449 | 6 | candidate |
| 1.81842 d | 199.2 | 0.294 | 4.982 | 0 |  (0 transits with data) |
| 12.1238 d | 337.6 | 0.616 | 4.954 | 0 |  (0 transits with data) |
| 5.892824 d | 106.3 | 2.79 | 4.905 | 89 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

