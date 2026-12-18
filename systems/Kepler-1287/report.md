# Kepler-1287

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158985675 | 3 | 2 min | 46,146 | 2460480 to 2460559 |
| Kepler | kplr010068659 | 17 | 29 min | 64,791 | 2454965 to 2456424 |

## Kepler-1287 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.91) | — | — | — | — | — | — | — | not run |
| Kepler | 117 | folded (SNR 14.1) | — | 0.01546 +0.00059 −0.00066 | 88.15 +0.18 −0.18 | 0.730 +0.040 −0.050 | 22.54 +1.05 −0.98 | 2.743 +0.139 −0.123 | 239 +19 −20 | ok, 115 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.91; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 127 transits folded at one period: T0 2455695.67374 ± 0.0024, P 11.4768591 ± 0.0000655 d, 198 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1287 b folded, Kepler](figures/Kepler-1287_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1287 b subtracted; 45,876 points over 79.3181 d, white noise 22210 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.482228 d | 5805 | 0.85 | 5.573 | 25 | candidate |
| 5.815125 d | 7756 | 0.921 | 5.409 | 12 | candidate |
| 2.602283 d | 6778 | 0.548 | 5.278 | 25 | candidate |
| 0.8251821 d | 5573 | 0.244 | 5.065 | 77 | candidate |
| 0.6501998 d | 3273 | 0.552 | 5.021 | 97 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1287 b subtracted; 64,543 points over 1459.45 d, white noise 319 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.91477 d | 210.8 | 0.872 | 6.084 | 0 |  (0 transits with data) |
| 2.334059 d | 92.17 | 0.436 | 5.702 | 0 |  (0 transits with data) |
| 4.659607 d | 96.09 | 0.675 | 5.359 | 0 |  (0 transits with data) |
| 1.925176 d | 67.06 | 0.587 | 5.358 | 0 |  (0 transits with data) |
| 5.969175 d | 103.2 | 0.723 | 5.221 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

