# Kepler-269

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122297877 | 1 | 2 min | 15,232 | 2460480 to 2460506 |
| Kepler | kplr006359320 | 17 | 29 min, 59 s | 290,314 | 2455185 to 2456424 |

## Kepler-269 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.48) | — | — | — | — | — | — | — | not run |
| Kepler | 176 | folded (SNR 26.1) | — | 0.02224 +0.00139 −0.00084 | 87.38 +1.81 −2.27 | 0.483 +0.235 −0.315 | 10.42 +1.29 −2.01 | 3.514 +0.082 −0.073 | 494 +64 −37 | ok, 173 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.48; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 194 transits folded at one period: T0 2455802.69132 ± 0.00279, P 5.3266509 ± 0.0000416 d, 482 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-269 b folded, Kepler](figures/Kepler-269_b_kepler_fold.svg)

## Kepler-269 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.54) | — | — | — | — | — | — | — | not run |
| Kepler | 116 | folded (SNR 9.12) | — | 0.01439 +0.00088 −0.00086 | 88.42 +1.15 −1.54 | 0.402 +0.254 −0.283 | 14.30 +1.78 −2.35 | 3.969 +0.260 −0.240 | 207 +26 −24 | ok, 116 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.54; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 129 transits folded at one period: T0 2455801.28543 ± 0.00434, P 8.1280759 ± 0.000122 d, 187 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-269 c folded, Kepler](figures/Kepler-269_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-269 b, Kepler-269 c subtracted; 15,118 points over 26.4088 d, white noise 52080 ppm; periods 0.5 to 13.204 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6619276 d | 14720 | 0.465 | 5.073 | 32 | candidate |
| 0.549713 d | 16890 | 0.285 | 4.988 | 38 | candidate |
| 0.8858444 d | 15820 | 0.513 | 4.977 | 24 | candidate |
| 1.999813 d | 16060 | 1.23 | 4.864 | 10 | candidate |
| 1.323683 d | 19010 | 0.498 | 4.797 | 16 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-269 b, Kepler-269 c subtracted; 289,362 points over 1238.55 d, white noise 564.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.23. Listed: 2.836689 d (122 ppm, SNR 8.989, 336 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.836689 d | 122 | 2.99 | 8.989 | 336 | threshold |
| 5.673468 d | 147.4 | 2.73 | 7.297 | 167 | unstable |
| 14.18362 d | 193.7 | 3.14 | 6.708 | 70 | alias |
| 11.34704 d | 193.1 | 2.48 | 6.34 | 81 | alias |
| 1.418409 d | 62.89 | 2.59 | 6.072 | 672 | alias (odd/even depths differ by 5.8σ; odd/even depths differ by 5.5σ (10 and 125 ppm): an eclipsing binary at 2.8368 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

