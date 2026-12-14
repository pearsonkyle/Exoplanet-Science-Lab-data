# Kepler-1380

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158633475 | 2 | 2 min | 30,267 | 2460480 to 2460533 |
| Kepler | kplr006937402 | 16 | 29 min | 63,169 | 2455003 to 2456424 |

## Kepler-1380 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.27) | — | — | — | — | — | — | — | not run |
| Kepler | 130 | folded (SNR 9.27) | — | 0.01285 +0.00068 −0.00071 | 86.25 +0.74 −0.61 | 0.691 +0.061 −0.086 | 10.56 +0.94 −0.74 | 5.555 +0.209 −0.264 | 165 +18 −18 | ok, 130 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.27; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 137 transits folded at one period: T0 2455716.88518 ± 0.00603, P 10.3106376 ± 0.000151 d, 134 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1380 b folded, Kepler](figures/Kepler-1380_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1380 b subtracted; 30,073 points over 53.2489 d, white noise 40050 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.168283 d | 22550 | 0.834 | 6.142 | 7 | candidate |
| 11.9563 d | 22160 | 1.56 | 5.603 | 3 | candidate (single event: one transit carries 72% of the SNR²) |
| 6.651405 d | 17950 | 1.05 | 5.407 | 7 | candidate |
| 3.825906 d | 13860 | 1.07 | 5.405 | 11 | candidate |
| 4.588919 d | 7250 | 3.83 | 5.318 | 11 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1380 b subtracted; 62,970 points over 1421.2 d, white noise 474 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.65743 d | 224.6 | 2.11 | 5.644 | 44 | candidate |
| 1.28377 d | 90.81 | 0.513 | 5.463 | 0 |  (0 transits with data) |
| 1.814567 d | 85.27 | 0.767 | 5.216 | 0 |  (0 transits with data) |
| 6.115151 d | 133.3 | 1.02 | 5.151 | 15 | candidate |
| 3.178762 d | 116.1 | 0.691 | 5.109 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

