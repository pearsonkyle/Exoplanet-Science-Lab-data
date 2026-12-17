# Kepler-715

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164552984 | 3 | 2 min | 46,366 | 2460313 to 2460533 |
| Kepler | kplr007663691 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-715 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.6) | — | — | — | — | — | — | — | not run |
| Kepler | 135 | folded (SNR 60.2) | — | 0.02612 +0.00033 −0.00031 | 89.64 +0.25 −0.37 | 0.100 +0.102 −0.071 | 15.96 +0.19 −0.24 | 4.879 +0.045 −0.043 | 682 +17 −16 | ok, 135 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.6; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 145 transits folded at one period: T0 2455690.41191 ± 0.00417, P 10.0065476 ± 0.0000991 d, 730 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-715 b folded, Kepler](figures/Kepler-715_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-715 b subtracted; 46,072 points over 220.278 d, white noise 24190 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 4.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.652531 d | 9344 | 0.929 | 5.857 | 10 | candidate |
| 2.496604 d | 6185 | 0.778 | 5.679 | 25 | alias |
| 4.721305 d | 9069 | 0.72 | 5.629 | 13 | candidate |
| 8.496189 d | 12730 | 0.666 | 5.553 | 7 | candidate |
| 2.996113 d | 5984 | 0.896 | 5.528 | 22 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-715 b subtracted; 64,605 points over 1459.45 d, white noise 382 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.406053 d | 73.09 | 0.525 | 5.28 | 0 |  (0 transits with data) |
| 2.423288 d | 74.99 | 0.837 | 5.193 | 0 |  (0 transits with data) |
| 6.983087 d | 125.7 | 0.823 | 5.18 | 0 |  (0 transits with data) |
| 0.5653543 d | 67.7 | 0.233 | 5.177 | 0 |  (0 transits with data) |
| 3.038858 d | 78.36 | 0.9 | 5.082 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

