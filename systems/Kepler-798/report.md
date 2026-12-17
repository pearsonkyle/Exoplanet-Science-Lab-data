# Kepler-798

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63214717 | 4 | 2 min | 72,943 | 2460313 to 2460559 |
| Kepler | kplr006693640 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-798 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.51) | — | — | — | — | — | — | — | not run |
| Kepler | 96 | folded (SNR 37) | — | 0.01574 +0.00025 −0.00024 | 89.66 +0.23 −0.38 | 0.113 +0.121 −0.079 | 19.13 +0.26 −0.37 | 5.515 +0.058 −0.056 | 248 +8 −7 | ok, 96 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.51; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 106 transits folded at one period: T0 2455700.87269 ± 0.00493, P 13.7193876 ± 0.000161 d, 243 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-798 b folded, Kepler](figures/Kepler-798_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-798 b subtracted; 72,589 points over 246.344 d, white noise 12380 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 3.97. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7447104 d | 1556 | 2.72 | 9.849 | 136 | threshold (secondary eclipse at phase 0.686, 72% of the transit's depth (SNR 7.2): a companion that bright is a star (eclipsing binary)) |
| 0.9915552 d | 1450 | 2.97 | 8.283 | 102 | threshold |
| 1.240979 d | 1465 | 2.83 | 7.457 | 84 | threshold |
| 1.489504 d | 1459 | 3.38 | 7.406 | 69 | alias |
| 1.737865 d | 1433 | 3.5 | 6.936 | 62 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-798 b subtracted; 64,567 points over 1459.41 d, white noise 192.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.80827 d | 58.01 | 1.83 | 5.495 | 113 | candidate |
| 6.048775 d | 47.72 | 1.24 | 5.204 | 111 | candidate |
| 3.252928 d | 34.54 | 1.19 | 5.001 | 161 | candidate |
| 6.542986 d | 49.9 | 1.12 | 4.942 | 52 | candidate |
| 1.775484 d | 35.55 | 0.58 | 4.879 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

