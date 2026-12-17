# Kepler-787

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137318289 | 1 | 2 min | 17,069 | 2460313 to 2460340 |
| Kepler | kplr003444588 | 22 | 29 min, 59 s | 456,863 | 2454965 to 2456424 |

## Kepler-787 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 24 | not recovered (fold SNR 4.16) | — | — | — | — | — | — | — | not run |
| Kepler | 1370 | folded (SNR 21.2) | — | 0.01769 +0.00177 −0.00170 | 83.10 +2.13 −1.40 | 0.621 +0.109 −0.181 | 5.14 +0.21 −0.21 | 1.125 +0.134 −0.122 | 313 +66 −57 | ok, 152 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.16; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1467 transits folded at one period: T0 2455694.59710 ± 0.00113, P 0.9283135 ± 0.00000249 d, 295 ppm in the fold.

Kepler fit: 152 of 303 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-787 b folded, Kepler](figures/Kepler-787_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-787 b subtracted; 16,959 points over 26.6623 d, white noise 44820 ppm; periods 0.5 to 13.331 d; the periodogram's noise floor is SNR 2.69. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6170107 d | 11950 | 3.8 | 8.238 | 40 | threshold |
| 1.234972 d | 15640 | 2.84 | 7.471 | 19 | alias |
| 3.70885 d | 21360 | 2.18 | 6.347 | 7 | alias |
| 4.94518 d | 26790 | 1.68 | 5.752 | 5 | alias |
| 3.085936 d | 17960 | 2.65 | 5.348 | 8 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-787 b subtracted; 455,991 points over 1459.45 d, white noise 817.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6241841 d | 190.4 | 0.143 | 5.445 | 446 | alias |
| 0.7703671 d | 119 | 0.435 | 5.387 | 362 | candidate |
| 0.8028544 d | 102.5 | 0.605 | 5.352 | 350 | alias |
| 1.164547 d | 114.8 | 0.671 | 5.216 | 242 | candidate |
| 1.821132 d | 131 | 0.785 | 5.163 | 152 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

