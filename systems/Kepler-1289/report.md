# Kepler-1289

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 184428068 | 4 | 2 min | 73,233 | 2460313 to 2460559 |
| Kepler | kplr005807769 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1289 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 2.65) | — | — | — | — | — | — | — | not run |
| Kepler | 172 | folded (SNR 14) | — | 0.01242 +0.00053 −0.00053 | 87.35 +0.44 −0.37 | 0.666 +0.054 −0.081 | 14.37 +0.97 −0.78 | 3.244 +0.144 −0.145 | 154 +13 −13 | ok, 172 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.65; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 182 transits folded at one period: T0 2455692.37940 ± 0.0027, P 7.9901831 ± 0.0000512 d, 129 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1289 b folded, Kepler](figures/Kepler-1289_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1289 b subtracted; 72,891 points over 246.345 d, white noise 21550 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.728303 d | 4942 | 1.06 | 5.502 | 22 | candidate |
| 18.47499 d | 7399 | 1.46 | 5.103 | 6 | candidate |
| 0.5328794 d | 2190 | 0.519 | 5.008 | 190 | candidate |
| 3.560935 d | 3949 | 1.01 | 4.742 | 27 | candidate |
| 4.028089 d | 3831 | 1.15 | 4.67 | 24 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1289 b subtracted; 64,551 points over 1459.45 d, white noise 266.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.170369 d | 101.5 | 0.455 | 5.787 | 0 |  (0 transits with data) |
| 9.585704 d | 92.35 | 1.29 | 5.735 | 77 | candidate |
| 42.50993 d | 166.4 | 1.66 | 5.72 | 32 | alias |
| 6.690913 d | 63.35 | 1.41 | 5.007 | 163 | candidate |
| 6.620022 d | 68.49 | 1.05 | 4.733 | 25 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

