# Kepler-1335

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164827658 | 6 | 2 min | 103,992 | 2459391 to 2460533 |
| Kepler | kplr006586746 | 13 | 29 min | 50,173 | 2454965 to 2456391 |

## Kepler-1335 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | not recovered (fold SNR 2.07) | — | — | — | — | — | — | — | not run |
| Kepler | 167 | folded (SNR 16.8) | — | 0.01723 +0.00077 −0.00075 | 88.46 +0.53 −0.37 | 0.475 +0.096 −0.153 | 17.65 +0.87 −0.73 | 2.438 +0.111 −0.109 | 297 +27 −25 | ok, 166 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.07; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 182 transits folded at one period: T0 2455679.93116 ± 0.00223, P 6.2640894 ± 0.0000339 d, 269 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1335 b folded, Kepler](figures/Kepler-1335_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1335 b subtracted; 103,574 points over 1142.48 d, white noise 31870 ppm; periods 0.5 to 90.487 d; the periodogram's noise floor is SNR 5.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.123512 d | 6208 | 1.72 | 6.303 | 24 | residue |
| 1.265487 d | 2473 | 2.31 | 6.297 | 114 | candidate |
| 6.594338 d | 14620 | 0.31 | 6.16 | 23 | unstable |
| 4.241024 d | 5170 | 1.58 | 5.893 | 34 | candidate |
| 2.82872 d | 2460 | 3.75 | 5.16 | 50 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1335 b subtracted; 50,000 points over 1426.41 d, white noise 410.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.179188 d | 89.53 | 1 | 4.917 | 12 | candidate |
| 2.35431 d | 82.33 | 0.817 | 4.755 | 0 |  (0 transits with data) |
| 97.26807 d | 262.6 | 3.14 | 4.694 | 11 | candidate |
| 14.66747 d | 126.2 | 2.12 | 4.584 | 68 | candidate |
| 51.87502 d | 178.5 | 3.23 | 4.515 | 22 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

