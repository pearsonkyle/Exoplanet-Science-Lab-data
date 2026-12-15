# Kepler-1471

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 416282121 | 3 | 2 min | 46,532 | 2460480 to 2460559 |
| Kepler | kplr011810124 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1471 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 2.56) | — | — | — | — | — | — | — | not run |
| Kepler | 370 | folded (SNR 13.4) | — | 0.01304 +0.00066 −0.00064 | 88.93 +0.72 −0.87 | 0.204 +0.162 −0.137 | 10.99 +0.44 −0.43 | 2.498 +0.092 −0.140 | 170 +18 −16 | ok, 176 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.56; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 397 transits folded at one period: T0 2455692.57991 ± 0.00196, P 3.6389868 ± 0.0000169 d, 167 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1471 b folded, Kepler](figures/Kepler-1471_b_kepler_fold.svg)

## Kepler-1471 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 1.66) | — | — | — | — | — | — | — | not run |
| Kepler | 121 | folded (SNR 11.3) | — | 0.01462 +0.00068 −0.00073 | 89.19 +0.51 −0.38 | 0.350 +0.143 −0.213 | 24.58 +1.12 −1.23 | 3.417 +0.162 −0.149 | 214 +20 −21 | ok, 120 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.66; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 126 transits folded at one period: T0 2455691.53284 ± 0.00289, P 11.6044694 ± 0.0000796 d, 208 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1471 c folded, Kepler](figures/Kepler-1471_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1471 b, Kepler-1471 c subtracted; 46,270 points over 79.3182 d, white noise 28830 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.78646 d | 16710 | 0.643 | 5.904 | 7 | candidate |
| 0.8511575 d | 4829 | 0.552 | 5.198 | 74 | candidate |
| 1.175712 d | 5102 | 0.66 | 5.021 | 52 | candidate |
| 2.893139 d | 6185 | 0.964 | 4.962 | 24 | alias |
| 0.9850883 d | 4610 | 0.624 | 4.937 | 65 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1471 b, Kepler-1471 c subtracted; 64,608 points over 1459.45 d, white noise 448.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.14007 d | 103.4 | 0.512 | 5.184 | 0 |  (0 transits with data) |
| 2.282002 d | 82.13 | 0.791 | 4.962 | 0 |  (0 transits with data) |
| 0.6380832 d | 64.77 | 0.354 | 4.943 | 0 |  (0 transits with data) |
| 2.517429 d | 81.79 | 0.819 | 4.791 | 0 |  (0 transits with data) |
| 0.7863071 d | 45.11 | 0.797 | 4.655 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

