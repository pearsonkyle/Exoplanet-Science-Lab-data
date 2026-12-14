# Kepler-1255

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271538318 | 2 | 2 min | 36,472 | 2460507 to 2460559 |
| Kepler | kplr007212184 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1255 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.04) | — | — | — | — | — | — | — | not run |
| Kepler | 37 | folded (SNR 12.3) | — | 0.01457 +0.00061 −0.00064 | 89.61 +0.27 −0.36 | 0.244 +0.195 −0.164 | 35.32 +1.83 −2.37 | 7.648 +0.287 −0.287 | 212 +18 −18 | ok, 37 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.04; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 41 transits folded at one period: T0 2455691.01749 ± 0.00675, P 36.2924503 ± 0.000581 d, 200 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1255 b folded, Kepler](figures/Kepler-1255_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1255 b subtracted; 36,308 points over 52.6539 d, white noise 26010 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.93. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.52608 d | 3042 | 4.15 | 6.107 | 34 | candidate |
| 0.7625684 d | 2071 | 4.48 | 6.091 | 68 | alias |
| 3.051958 d | 3860 | 4.17 | 5.33 | 16 | alias |
| 3.215209 d | 7942 | 0.796 | 5.065 | 16 | candidate |
| 1.122926 d | 8006 | 0.255 | 4.833 | 45 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1255 b subtracted; 64,546 points over 1459.45 d, white noise 345.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.83004 d | 168.2 | 0.926 | 5.535 | 0 |  (0 transits with data) |
| 3.355013 d | 87.39 | 0.748 | 5.449 | 0 |  (0 transits with data) |
| 28.98117 d | 168.2 | 1.65 | 5.442 | 45 | alias |
| 17.24826 d | 101.8 | 2.56 | 5.225 | 78 | candidate |
| 22.08576 d | 101.9 | 3.02 | 5.149 | 64 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

