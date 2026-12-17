# Kepler-836

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158486560 | 4 | 2 min | 64,451 | 2460313 to 2460559 |
| Kepler | kplr009271752 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-836 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.28) | — | — | — | — | — | — | — | not run |
| Kepler | 118 | folded (SNR 49.3) | — | 0.02069 +0.00042 −0.00039 | 89.15 +0.45 −0.38 | 0.299 +0.117 −0.151 | 20.24 +0.71 −0.93 | 4.178 +0.052 −0.040 | 428 +17 −16 | ok, 118 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.28; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 127 transits folded at one period: T0 2455697.03871 ± 0.00355, P 11.3611052 ± 0.0000959 d, 464 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-836 b folded, Kepler](figures/Kepler-836_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-836 b subtracted; 64,092 points over 246.343 d, white noise 16820 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.229619 d | 6740 | 0.133 | 6.225 | 71 | candidate |
| 5.12305 d | 5195 | 0.887 | 6.224 | 18 | candidate |
| 5.480335 d | 9278 | 0.316 | 6.065 | 15 | candidate |
| 22.15051 d | 9400 | 1.1 | 5.753 | 4 | candidate |
| 0.777876 d | 3533 | 0.254 | 5.661 | 113 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-836 b subtracted; 64,590 points over 1459.45 d, white noise 260.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.474066 d | 37.62 | 1.84 | 5.76 | 531 | candidate |
| 6.496139 d | 81.32 | 1.03 | 5.723 | 16 | candidate |
| 5.752017 d | 77.51 | 0.912 | 5.506 | 0 |  (0 transits with data) |
| 1.654027 d | 52.92 | 0.554 | 5.429 | 0 |  (0 transits with data) |
| 5.354193 d | 62.01 | 1.29 | 5.417 | 148 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

