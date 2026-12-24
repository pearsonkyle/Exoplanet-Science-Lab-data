# Kepler-775

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137211068 | 9 | 30 min, 10 min, 2 min | 89,586 | 2458683 to 2460559 |
| Kepler | kplr006362874 | 17 | 29 min, 59 s | 115,441 | 2454954 to 2456424 |

## Kepler-775 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 240 | not recovered (fold SNR 4.66) | — | — | — | — | — | — | — | not run |
| Kepler | 1252 | folded (SNR 71) | — | 0.01229 +0.00058 −0.00059 | 87.76 +1.53 −1.92 | 0.189 +0.158 −0.129 | 4.78 +0.15 −0.14 | 1.548 +0.050 −0.069 | 151 +15 −14 | ok, 38 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.66; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1410 transits folded at one period: T0 2455688.45412 ± 0.00135, P 0.9748668 ± 0.0000031 d, 173 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-775 b folded, Kepler](figures/Kepler-775_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-775 b subtracted; 89,173 points over 1875.84 d, white noise 3890 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 71.26449 d | 335700 | 0.335 | 65.07 | 0 | threshold (0 transits with data) |
| 88.73587 d | 119900 | 0.239 | 39.85 | 0 | threshold (0 transits with data) |
| 87.11466 d | 117700 | 0.239 | 39.14 | 0 | threshold (0 transits with data) |
| 80.93588 d | 92750 | 0.239 | 35.69 | 1 | threshold (1 transit with data) |
| 53.08364 d | 90240 | 0.239 | 34.89 | 1 | threshold (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-775 b subtracted; 115,123 points over 1470.42 d, white noise 130.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 49.56414 d | 88.46 | 2.27 | 6.492 | 26 | candidate |
| 15.21589 d | 57.33 | 1.41 | 5.968 | 65 | alias |
| 0.7442432 d | 28.38 | 0.258 | 5.753 | 49 | alias |
| 9.364361 d | 32.44 | 2.39 | 5.748 | 141 | alias |
| 1.051838 d | 28.58 | 0.335 | 5.586 | 35 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)
