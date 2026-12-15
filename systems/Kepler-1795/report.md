# Kepler-1795

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120893436 | 2 | 2 min | 34,533 | 2460480 to 2460533 |
| Kepler | kplr004140813 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1795 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.72) | — | — | — | — | — | — | — | not run |
| Kepler | 103 | folded (SNR 18.3) | — | 0.02341 +0.00099 −0.00090 | 89.09 +0.28 −0.24 | 0.515 +0.093 −0.134 | 32.31 +2.28 −2.17 | 2.796 +0.081 −0.071 | 548 +47 −41 | ok, 99 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.72; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 110 transits folded at one period: T0 2455699.62315 ± 0.00242, P 13.3601813 ± 0.0000767 d, 501 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1795 b folded, Kepler](figures/Kepler-1795_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1795 b subtracted; 34,325 points over 53.2488 d, white noise 38560 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.293936 d | 23910 | 0.592 | 5.656 | 6 | candidate |
| 4.642235 d | 19520 | 0.525 | 5.508 | 10 | candidate |
| 2.871186 d | 13830 | 0.55 | 5.423 | 18 | candidate |
| 4.86801 d | 19030 | 0.578 | 5.366 | 9 | candidate |
| 2.518708 d | 11320 | 0.73 | 5.364 | 20 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1795 b subtracted; 64,566 points over 1459.45 d, white noise 566.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 49.84602 d | 359.4 | 2.51 | 6.419 | 27 | candidate |
| 4.72622 d | 191.1 | 0.828 | 6.286 | 0 |  (0 transits with data) |
| 3.932135 d | 205.4 | 0.458 | 5.552 | 0 |  (0 transits with data) |
| 10.55997 d | 268.9 | 0.748 | 5.503 | 0 |  (0 transits with data) |
| 6.596492 d | 158.6 | 1.28 | 5.485 | 119 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

