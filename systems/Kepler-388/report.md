# Kepler-388

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164786156 | 2 | 2 min | 34,722 | 2460507 to 2460559 |
| Kepler | kplr008544992 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-388 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 3.69) | — | — | — | — | — | — | — | not run |
| Kepler | 433 | folded (SNR 18.2) | — | 0.01220 +0.00102 −0.00091 | 88.88 +0.75 −1.08 | 0.247 +0.222 −0.163 | 12.44 +1.26 −1.03 | 1.870 +0.181 −0.198 | 149 +26 −21 | ok, 63 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.69; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 455 transits folded at one period: T0 2455693.36949 ± 0.00148, P 3.1732186 ± 0.0000112 d, 165 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-388 b folded, Kepler](figures/Kepler-388_b_kepler_fold.svg)

## Kepler-388 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.86) | — | — | — | — | — | — | — | not run |
| Kepler | 103 | folded (SNR 11.8) | — | 0.01268 +0.00058 −0.00053 | 89.60 +0.28 −0.36 | 0.230 +0.183 −0.158 | 32.31 +1.41 −1.98 | 3.068 +0.109 −0.092 | 161 +15 −13 | ok, 102 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.86; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 110 transits folded at one period: T0 2455691.99363 ± 0.00279, P 13.2972835 ± 0.0000881 d, 162 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-388 c folded, Kepler](figures/Kepler-388_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-388 b, Kepler-388 c subtracted; 34,508 points over 52.6507 d, white noise 15530 ppm; periods 0.5 to 26.325 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.421531 d | 7731 | 0.291 | 5.735 | 21 | candidate |
| 12.18936 d | 6497 | 1.75 | 5.707 | 5 | candidate |
| 6.093278 d | 4371 | 1.92 | 5.399 | 9 | alias |
| 1.25973 d | 4619 | 0.396 | 5.393 | 38 | alias |
| 1.780074 d | 5199 | 0.387 | 5.117 | 28 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-388 b, Kepler-388 c subtracted; 64,586 points over 1459.45 d, white noise 308.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.36417 d | 148.2 | 1.21 | 6.276 | 39 | candidate |
| 0.5621621 d | 68.4 | 0.181 | 5.722 | 0 |  (0 transits with data) |
| 2.0463 d | 94.67 | 0.334 | 5.696 | 0 |  (0 transits with data) |
| 2.361036 d | 93.85 | 0.38 | 5.591 | 0 |  (0 transits with data) |
| 2.279643 d | 81.22 | 0.442 | 5.352 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

