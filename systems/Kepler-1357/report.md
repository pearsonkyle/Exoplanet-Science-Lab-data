# Kepler-1357

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26472830 | 4 | 2 min | 63,809 | 2460480 to 2460584 |
| Kepler | kplr011963206 | 17 | 29 min | 64,796 | 2454965 to 2456424 |

## Kepler-1357 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 30 | not recovered (fold SNR 2.89) | — | — | — | — | — | — | — | not run |
| Kepler | 449 | folded (SNR 14.7) | — | 0.01273 +0.00056 −0.00058 | 87.70 +1.21 −0.97 | 0.378 +0.138 −0.199 | 9.33 +0.40 −0.39 | 2.304 +0.121 −0.116 | 162 +15 −15 | ok, 447 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.89; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 478 transits folded at one period: T0 2455692.83371 ± 0.00187, P 3.0091249 ± 0.0000134 d, 162 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1357 b folded, Kepler](figures/Kepler-1357_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1357 b subtracted; 63,455 points over 104.447 d, white noise 22350 ppm; periods 0.5 to 52.223 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.88219 d | 12570 | 1.44 | 6.386 | 4 | candidate (single event: one transit carries 53% of the SNR²) |
| 30.59538 d | 17780 | 0.846 | 6.341 | 3 | candidate (single event: one transit carries 81% of the SNR²) |
| 21.29951 d | 11060 | 1.27 | 6.119 | 5 | candidate (single event: one transit carries 52% of the SNR²) |
| 2.472069 d | 4579 | 0.756 | 5.264 | 37 | candidate |
| 2.239215 d | 7873 | 0.232 | 5.216 | 41 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1357 b subtracted; 64,588 points over 1459.45 d, white noise 427.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.785532 d | 146.8 | 0.651 | 5.752 | 0 |  (0 transits with data) |
| 0.6506593 d | 103.1 | 0.165 | 5.539 | 0 |  (0 transits with data) |
| 3.396106 d | 91.59 | 1.07 | 5.474 | 70 | candidate |
| 1.335253 d | 51.17 | 1.23 | 5.257 | 494 | candidate |
| 1.980385 d | 89.14 | 0.533 | 4.932 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

