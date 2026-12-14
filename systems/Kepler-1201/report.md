# Kepler-1201

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 377915758 | 2 | 2 min | 36,548 | 2460507 to 2460559 |
| Kepler | kplr005629538 | 14 | 29 min | 51,814 | 2454965 to 2456424 |

## Kepler-1201 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.49) | — | — | — | — | — | — | — | not run |
| Kepler | 73 | folded (SNR 17) | — | 0.01577 +0.00099 −0.00075 | 88.57 +0.95 −0.93 | 0.573 +0.182 −0.348 | 22.84 +4.14 −4.52 | 4.272 +0.131 −0.115 | 249 +32 −23 | ok, 72 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.49; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 80 transits folded at one period: T0 2455696.04626 ± 0.00366, P 15.1872520 ± 0.000132 d, 226 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1201 b folded, Kepler](figures/Kepler-1201_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1201 b subtracted; 36,400 points over 52.6538 d, white noise 21340 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.94. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.22134 d | 6778 | 3.39 | 5.57 | 4 | candidate |
| 5.24298 d | 8649 | 0.794 | 5.152 | 9 | candidate |
| 6.310619 d | 7485 | 1.17 | 5.068 | 8 | candidate |
| 0.838523 d | 3558 | 0.674 | 5.049 | 61 | candidate |
| 2.121369 d | 4685 | 0.921 | 4.96 | 25 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1201 b subtracted; 51,617 points over 1459.45 d, white noise 288.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.173164 d | 146.4 | 0.814 | 6.922 | 0 |  (0 transits with data) |
| 3.295885 d | 54.44 | 1.74 | 5.602 | 317 | candidate |
| 2.8903 d | 56.84 | 1.32 | 5.414 | 240 | candidate |
| 3.693658 d | 77.1 | 0.903 | 5.412 | 0 |  (0 transits with data) |
| 1.573857 d | 57.44 | 0.686 | 5.352 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

