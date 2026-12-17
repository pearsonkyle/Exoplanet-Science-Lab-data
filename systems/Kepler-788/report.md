# Kepler-788

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122224871 | 3 | 2 min | 50,935 | 2460313 to 2460533 |
| Kepler | kplr003438507 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-788 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.13) | — | — | — | — | — | — | — | not run |
| Kepler | 164 | folded (SNR 19) | — | 0.01567 +0.00039 −0.00040 | 89.56 +0.31 −0.48 | 0.081 +0.088 −0.058 | 10.60 +0.48 −0.24 | 6.117 +0.147 −0.269 | 245 +12 −12 | ok, 162 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.13; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 173 transits folded at one period: T0 2455691.57519 ± 0.00535, P 8.3983523 ± 0.000107 d, 227 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-788 b folded, Kepler](figures/Kepler-788_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-788 b subtracted; 50,621 points over 220.276 d, white noise 34440 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 4.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.107624 d | 11040 | 0.335 | 5.487 | 35 | alias |
| 2.923616 d | 3639 | 3.9 | 5.378 | 27 | candidate |
| 26.19771 d | 8448 | 6.77 | 5.375 | 3 | candidate |
| 4.938792 d | 10860 | 0.905 | 5.219 | 12 | candidate |
| 7.229445 d | 9227 | 1.62 | 5.157 | 10 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-788 b subtracted; 64,575 points over 1459.45 d, white noise 485.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.614017 d | 148.8 | 0.541 | 5.579 | 0 |  (0 transits with data) |
| 17.79319 d | 188.7 | 1.51 | 5.274 | 70 | candidate |
| 1.811861 d | 115.9 | 0.38 | 5.186 | 0 |  (0 transits with data) |
| 7.692248 d | 104.6 | 1.96 | 5.12 | 172 | unstable |
| 0.6611429 d | 88.07 | 0.232 | 5.086 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

