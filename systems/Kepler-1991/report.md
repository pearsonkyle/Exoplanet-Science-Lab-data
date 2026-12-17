# Kepler-1991

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164831457 | 2 | 2 min | 29,754 | 2460480 to 2460559 |
| Kepler | kplr008804283 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1991 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.24) | — | — | — | — | — | — | — | not run |
| Kepler | 99 | folded (SNR 13.3) | — | 0.01223 +0.00052 −0.00054 | 88.99 +0.50 −0.32 | 0.413 +0.112 −0.195 | 23.44 +1.16 −1.08 | 3.998 +0.136 −0.175 | 150 +13 −13 | ok, 97 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.24; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 110 transits folded at one period: T0 2455688.18189 ± 0.00331, P 13.2606822 ± 0.000104 d, 145 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1991 b folded, Kepler](figures/Kepler-1991_b_kepler_fold.svg)

## Kepler-1991 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.15) | — | — | — | — | — | — | — | not run |
| Kepler | 58 | folded (SNR 39.4) | — | 0.02173 +0.00042 −0.00043 | 89.53 +0.26 −0.26 | 0.279 +0.131 −0.155 | 33.91 +1.12 −1.58 | 5.028 +0.079 −0.055 | 472 +19 −19 | ok, 58 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.15; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 64 transits folded at one period: T0 2455700.97302 ± 0.00427, P 22.7901434 ± 0.000231 d, 489 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1991 c folded, Kepler](figures/Kepler-1991_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1991 b, Kepler-1991 c subtracted; 29,591 points over 79.3176 d, white noise 18300 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 2.98. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.309467 d | 7175 | 0.792 | 5.323 | 10 | candidate |
| 1.087614 d | 4221 | 0.609 | 5.312 | 37 | candidate |
| 10.9444 d | 12120 | 1.29 | 5.151 | 2 | alias (single event: one transit carries 64% of the SNR²) |
| 0.9429668 d | 4184 | 0.488 | 5.149 | 44 | candidate |
| 7.296168 d | 5976 | 1.39 | 4.979 | 7 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1991 b, Kepler-1991 c subtracted; 64,583 points over 1459.45 d, white noise 265.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.68874 d | 134.7 | 4.81 | 6.099 | 19 | candidate |
| 2.222906 d | 63.81 | 0.575 | 5.664 | 0 |  (0 transits with data) |
| 12.81424 d | 62.41 | 3.34 | 5.541 | 105 | alias |
| 7.709523 d | 53.06 | 2.6 | 5.487 | 181 | candidate |
| 7.201369 d | 77.11 | 1.17 | 5.424 | 65 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

