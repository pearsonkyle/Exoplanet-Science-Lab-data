# Kepler-1956

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27233725 | 4 | 2 min | 69,016 | 2460368 to 2460584 |
| Kepler | kplr011718389 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1956 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 2.78) | — | — | — | — | — | — | — | not run |
| Kepler | 226 | folded (SNR 11.2) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.78; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 243 transits folded at one period: T0 2455693.39583 ± 0.00172, P 5.9437447 ± 0.0000243 d, 229 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1956 b subtracted; 68,690 points over 216.64 d, white noise 35180 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 4.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.518607 d | 7886 | 0.442 | 5.945 | 62 | candidate |
| 1.818878 d | 13770 | 0.151 | 5.595 | 53 | candidate |
| 1.690863 d | 5916 | 0.718 | 5.346 | 55 | candidate |
| 4.556491 d | 12620 | 0.411 | 5.335 | 21 | candidate |
| 4.217909 d | 7672 | 0.9 | 5.325 | 26 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1956 b subtracted; 64,563 points over 1459.45 d, white noise 523.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.625626 d | 117 | 0.492 | 5.635 | 0 |  (0 transits with data) |
| 1.090384 d | 116.6 | 0.329 | 5.591 | 0 |  (0 transits with data) |
| 1.746457 d | 137 | 0.362 | 5.456 | 0 |  (0 transits with data) |
| 4.027207 d | 186.6 | 0.438 | 5.388 | 0 |  (0 transits with data) |
| 1.254862 d | 101.6 | 0.452 | 5.35 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

