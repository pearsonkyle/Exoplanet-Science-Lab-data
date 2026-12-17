# Kepler-1994

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273043474 | 9 | 30 min, 2 min | 127,430 | 2458683 to 2460559 |
| Kepler | kplr009602613 | 21 | 29 min, 59 s | 404,241 | 2454954 to 2456424 |

## Kepler-1994 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 51 | not recovered (fold SNR 1.79) | — | — | — | — | — | — | — | not run |
| Kepler | 231 | folded (SNR 12.9) | — | 0.00498 +0.00026 −0.00025 | 87.42 +0.84 −0.61 | 0.492 +0.103 −0.149 | 10.91 +0.42 −0.39 | 2.849 +0.148 −0.196 | 25 +3 −2 | ok, 222 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.79; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 255 transits folded at one period: T0 2455690.98074 ± 0.0024, P 4.6122200 ± 0.0000261 d, 25.5 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1994 b folded, Kepler](figures/Kepler-1994_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1994 b subtracted; 126,885 points over 1875.82 d, white noise 2147 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.59. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.07661 d | 1387 | 2.05 | 6.11 | 2 | candidate (single event: one transit carries 52% of the SNR²) |
| 73.20909 d | 1180 | 1.59 | 6.045 | 4 | candidate |
| 67.35374 d | 1207 | 1.88 | 5.927 | 3 | candidate |
| 58.67861 d | 961.7 | 1.86 | 5.853 | 4 | candidate |
| 1.891224 d | 255.1 | 0.941 | 5.742 | 93 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1994 b subtracted; 401,989 points over 1470.42 d, white noise 61.81 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.3. Listed: 7.57303 d (24.95 ppm, SNR 9.818, 139 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.57303 d | 24.95 | 2.76 | 9.818 | 139 | threshold |
| 15.14579 d | 31.94 | 1.88 | 7.312 | 70 | alias |
| 22.71874 d | 32.15 | 2.53 | 6.951 | 46 | alias |
| 90.92016 d | 43.84 | 4.02 | 6.077 | 11 | candidate (one transit deviates (epoch 10, 3.9σ; another planet's transit or a gap's edge?)) |
| 9.899128 d | 11.88 | 4.72 | 5.633 | 110 | candidate (one transit deviates (epoch 98, 4.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

