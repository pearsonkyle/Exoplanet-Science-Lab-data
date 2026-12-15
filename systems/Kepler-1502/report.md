# Kepler-1502

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 184298883 | 4 | 2 min | 72,744 | 2460313 to 2460559 |
| Kepler | kplr004282191 | 14 | 29 min | 51,817 | 2454965 to 2456424 |

## Kepler-1502 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 1.45) | — | — | — | — | — | — | — | not run |
| Kepler | 24 | folded (SNR 14.8) | — | 0.01594 +0.00056 −0.00059 | 89.00 +0.26 −0.22 | 0.562 +0.079 −0.117 | 32.04 +2.31 −2.07 | 8.456 +0.239 −0.265 | 254 +18 −19 | ok, 24 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.45; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 32 transits folded at one period: T0 2455695.58123 ± 0.00747, P 41.7083491 ± 0.00074 d, 230 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1502 b folded, Kepler](figures/Kepler-1502_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1502 b subtracted; 72,411 points over 246.345 d, white noise 14580 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.04903 d | 5943 | 4.11 | 6.266 | 3 | candidate |
| 0.7971609 d | 1950 | 0.778 | 6.138 | 127 | candidate |
| 3.98556 d | 2984 | 1.29 | 5.463 | 27 | candidate |
| 12.62147 d | 3632 | 3.01 | 5.389 | 8 | candidate |
| 2.155846 d | 2670 | 0.827 | 5.287 | 47 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1502 b subtracted; 51,638 points over 1459.45 d, white noise 233.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.94. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.802536 d | 20.26 | 12 | 7.695 | 603 | threshold |
| 3.604754 d | 26.75 | 9.15 | 6.239 | 297 | alias |
| 11.7866 d | 87.7 | 1.71 | 5.355 | 90 | candidate |
| 16.2792 d | 59.53 | 6.03 | 5.345 | 65 | candidate |
| 9.011917 d | 33.28 | 10.4 | 5.298 | 121 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

