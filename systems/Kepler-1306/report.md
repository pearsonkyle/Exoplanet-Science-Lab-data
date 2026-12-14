# Kepler-1306

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr010018233 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1306 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 80 | folded (SNR 13.8) | — | 0.02177 +0.00191 −0.00169 | 88.11 +0.13 −0.11 | 0.917 +0.018 −0.020 | 27.90 +1.50 −1.34 | 2.018 +0.135 −0.152 | 474 +87 −71 | ok, 31 windows |

Kepler: too shallow to time transit by transit; all 90 transits folded at one period: T0 2455700.22587 ± 0.00174, P 16.2960002 ± 0.0000672 d, 315 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1306 b folded, Kepler](figures/Kepler-1306_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1306 b subtracted; 64,574 points over 1459.45 d, white noise 359.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5001853 d | 74.35 | 0.192 | 5.993 | 0 |  (0 transits with data) |
| 1.756783 d | 78.52 | 0.5 | 5.399 | 0 |  (0 transits with data) |
| 6.785456 d | 136.2 | 0.658 | 5.38 | 0 |  (0 transits with data) |
| 0.9361695 d | 65.37 | 0.372 | 5.321 | 0 |  (0 transits with data) |
| 0.8712046 d | 60.26 | 0.394 | 5.227 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

