# Kepler-1923

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 170346220 | 4 | 2 min | 74,112 | 2460313 to 2460559 |
| Kepler | kplr005213230 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1923 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.02) | — | — | — | — | — | — | — | not run |
| Kepler | 28 | folded (SNR 9.2) | — | 0.01146 +0.00071 −0.00062 | 89.55 +0.28 −0.36 | 0.375 +0.207 −0.230 | 46.18 +3.93 −4.95 | 8.047 +0.434 −0.372 | 131 +17 −14 | ok, 27 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.02; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 28 transits folded at one period: T0 2455675.54639 ± 0.00928, P 52.6090583 ± 0.00116 d, 119 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1923 b folded, Kepler](figures/Kepler-1923_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1923 b subtracted; 73,783 points over 246.345 d, white noise 22400 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.45. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8556607 d | 2060 | 3.16 | 9.134 | 123 | threshold (inconsistent depths: χ²/dof 1.8) |
| 1.283892 d | 1696 | 4.72 | 7.554 | 83 | alias (inconsistent depths: χ²/dof 1.9) |
| 1.711455 d | 2309 | 3.09 | 7.115 | 61 | alias (one transit deviates (epoch 129, 3.1σ; another planet's transit or a gap's edge?)) |
| 13.39455 d | 7692 | 2.73 | 6.816 | 6 | candidate |
| 13.74401 d | 4768 | 5.07 | 6.75 | 8 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1923 b subtracted; 64,588 points over 1459.45 d, white noise 242.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.0628 d | 116.1 | 1.43 | 5.92 | 55 | alias |
| 28.47476 d | 136.4 | 1.47 | 5.891 | 46 | candidate |
| 19.07466 d | 99.81 | 1.65 | 5.402 | 65 | candidate |
| 46.68546 d | 105.9 | 3.18 | 5.4 | 31 | candidate |
| 7.756874 d | 64.11 | 1.5 | 5.321 | 168 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

