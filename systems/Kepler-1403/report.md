# Kepler-1403

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122605691 | 1 | 2 min | 18,764 | 2460340 to 2460367 |
| Kepler | kplr003848275 | 16 | 29 min | 63,170 | 2455003 to 2456424 |

## Kepler-1403 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.93) | — | — | — | — | — | — | — | not run |
| Kepler | 250 | folded (SNR 13.4) | — | 0.01618 +0.00065 −0.00057 | 85.42 +0.78 −0.71 | 0.724 +0.049 −0.072 | 9.06 +0.76 −0.67 | 3.141 +0.109 −0.106 | 262 +21 −18 | ok, 247 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.93; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 271 transits folded at one period: T0 2455712.69414 ± 0.0026, P 5.1949125 ± 0.0000329 d, 215 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1403 b folded, Kepler](figures/Kepler-1403_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1403 b subtracted; 18,677 points over 27.6588 d, white noise 52750 ppm; periods 0.5 to 13.829 d; the periodogram's noise floor is SNR 2.91. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.728342 d | 18240 | 1.07 | 5.317 | 10 | candidate |
| 0.6868244 d | 6627 | 1.82 | 5.005 | 38 | candidate |
| 6.719945 d | 18490 | 2.07 | 4.875 | 4 | candidate |
| 4.542351 d | 28030 | 0.711 | 4.839 | 6 | alias (single event: one transit carries 59% of the SNR²) |
| 2.995156 d | 21650 | 0.791 | 4.827 | 8 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1403 b subtracted; 62,984 points over 1421.19 d, white noise 564.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.684481 d | 113.9 | 0.603 | 5.606 | 0 |  (0 transits with data) |
| 0.7954642 d | 123.3 | 0.239 | 5.554 | 0 |  (0 transits with data) |
| 2.463092 d | 156.4 | 0.448 | 5.498 | 0 |  (0 transits with data) |
| 3.220386 d | 124.5 | 0.811 | 5.117 | 0 |  (0 transits with data) |
| 4.627419 d | 176.2 | 0.543 | 4.947 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

