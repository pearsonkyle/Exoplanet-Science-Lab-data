# Kepler-946

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 185057567 | 2 | 2 min | 36,187 | 2460507 to 2460559 |
| Kepler | kplr008197343 | 17 | 29 min | 64,799 | 2454965 to 2456424 |

## Kepler-946 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 1.68) | — | — | — | — | — | — | — | not run |
| Kepler | 114 | folded (SNR 17.2) | — | 0.02001 +0.00068 −0.00066 | 87.59 +0.22 −0.20 | 0.790 +0.028 −0.034 | 18.81 +1.05 −0.92 | 3.092 +0.098 −0.093 | 401 +28 −26 | ok, 112 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.68; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 124 transits folded at one period: T0 2455698.62060 ± 0.00268, P 11.7916282 ± 0.0000749 d, 317 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-946 b folded, Kepler](figures/Kepler-946_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-946 b subtracted; 36,025 points over 52.6543 d, white noise 49390 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.743477 d | 13590 | 0.521 | 5.307 | 28 | candidate |
| 3.485901 d | 20550 | 0.452 | 5.265 | 14 | candidate |
| 9.531145 d | 37070 | 0.346 | 5.069 | 5 | candidate |
| 0.730236 d | 7412 | 0.613 | 4.887 | 67 | candidate |
| 4.379014 d | 13850 | 0.94 | 4.749 | 12 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-946 b subtracted; 64,586 points over 1459.45 d, white noise 437.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.93287 d | 169.5 | 3.45 | 6.495 | 50 | candidate |
| 75.69057 d | 283 | 2.35 | 5.478 | 18 | candidate |
| 5.707298 d | 120.6 | 1.03 | 5.37 | 20 | candidate |
| 1.437236 d | 54.65 | 1.2 | 5.3 | 399 | candidate |
| 4.214598 d | 91.01 | 1.19 | 5.134 | 131 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

