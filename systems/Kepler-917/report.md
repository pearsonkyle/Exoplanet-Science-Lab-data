# Kepler-917

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 268383727 | 2 | 2 min | 36,354 | 2460368 to 2460584 |
| Kepler | kplr010686864 | 14 | 29 min | 51,733 | 2454965 to 2456424 |

## Kepler-917 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 3.33) | — | — | — | — | — | — | — | not run |
| Kepler | 362 | folded (SNR 20.5) | — | 0.02044 +0.00079 −0.00076 | 88.67 +0.94 −1.12 | 0.234 +0.183 −0.161 | 10.15 +0.46 −0.60 | 2.193 +0.091 −0.064 | 418 +33 −31 | ok, 182 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.33; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 390 transits folded at one period: T0 2455694.14372 ± 0.00187, P 2.9704320 ± 0.0000132 d, 424 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** velocity search incomplete.

![Kepler-917 b folded, Kepler](figures/Kepler-917_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-917 b subtracted; 36,193 points over 216.641 d, white noise 53750 ppm; periods 0.5 to 38.047 d; the periodogram's noise floor is SNR 4.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.962852 d | 22310 | 0.332 | 5.823 | 25 | alias |
| 0.5662585 d | 14210 | 0.218 | 5.719 | 91 | candidate |
| 1.307443 d | 17870 | 0.31 | 5.692 | 40 | candidate |
| 2.169011 d | 16630 | 0.569 | 5.399 | 23 | candidate |
| 0.6537337 d | 14030 | 0.227 | 5.239 | 75 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-917 b subtracted; 51,552 points over 1459.45 d, white noise 711.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.89843 d | 308.1 | 1.64 | 5.002 | 51 | candidate |
| 19.68552 d | 347.2 | 1.14 | 4.944 | 16 | candidate |
| 40.14294 d | 301.1 | 3 | 4.733 | 27 | alias |
| 26.69754 d | 372.5 | 1.21 | 4.517 | 19 | candidate |
| 1.42816 d | 162.8 | 0.294 | 4.262 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

