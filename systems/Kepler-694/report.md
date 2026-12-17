# Kepler-694

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122713147 | 2 | 2 min | 36,315 | 2460507 to 2460559 |
| Kepler | kplr005272878 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-694 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.8) | — | — | — | — | — | — | — | not run |
| Kepler | 217 | folded (SNR 64) | — | 0.02485 +0.00055 −0.00058 | 88.77 +0.68 −0.48 | 0.340 +0.113 −0.182 | 15.80 +0.66 −0.77 | 2.974 +0.064 −0.042 | 618 +28 −28 | ok, 213 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.8; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 228 transits folded at one period: T0 2455691.64633 ± 0.00251, P 6.3658364 ± 0.000038 d, 670 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-694 b folded, Kepler](figures/Kepler-694_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-694 b subtracted; 36,145 points over 52.6508 d, white noise 30460 ppm; periods 0.5 to 26.325 d; the periodogram's noise floor is SNR 2.94. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.861002 d | 14430 | 0.943 | 5.852 | 7 | candidate |
| 3.930627 d | 10290 | 0.888 | 5.742 | 14 | alias |
| 1.204071 d | 6880 | 0.558 | 5.208 | 41 | candidate |
| 11.78945 d | 14570 | 1.22 | 5.1 | 4 | candidate |
| 6.020846 d | 11870 | 0.793 | 5.011 | 9 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-694 b subtracted; 64,581 points over 1459.45 d, white noise 329 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.36472 d | 125.4 | 0.961 | 5.883 | 0 |  (0 transits with data) |
| 6.529104 d | 115.6 | 0.815 | 5.823 | 0 |  (0 transits with data) |
| 5.470197 d | 102.6 | 0.906 | 5.803 | 0 |  (0 transits with data) |
| 1.633293 d | 82.27 | 0.331 | 5.275 | 0 |  (0 transits with data) |
| 3.446916 d | 69.61 | 0.953 | 5.146 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

