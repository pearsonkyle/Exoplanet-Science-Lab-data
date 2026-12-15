# Kepler-1621

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273238089 | 2 | 2 min | 36,548 | 2460507 to 2460559 |
| Kepler | kplr008047428 | 17 | 29 min | 64,796 | 2454965 to 2456424 |

## Kepler-1621 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.12) | — | — | — | — | — | — | — | not run |
| Kepler | 15 | folded (SNR 8.08) | — | 0.01389 +0.00105 −0.00112 | 89.51 +0.19 −0.13 | 0.568 +0.109 −0.206 | 66.39 +4.37 −4.45 | 8.836 +0.972 −0.553 | 193 +30 −30 | ok, 15 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.12; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 16 transits folded at one period: T0 2455717.53367 ± 0.0112, P 92.2639819 ± 0.00245 d, 185 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1621 b folded, Kepler](figures/Kepler-1621_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1621 b subtracted; 36,399 points over 52.6541 d, white noise 41200 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.0009 d | 17490 | 1.37 | 5.616 | 5 | candidate |
| 24.91654 d | 35090 | 0.86 | 5.453 | 2 | candidate (single event: one transit carries 79% of the SNR²) |
| 0.9588135 d | 10490 | 0.346 | 5.381 | 51 | candidate |
| 3.24542 d | 11310 | 0.98 | 5.239 | 15 | candidate |
| 3.398594 d | 9720 | 1.27 | 5.214 | 15 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1621 b subtracted; 64,564 points over 1459.45 d, white noise 332.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.934302 d | 100.5 | 0.899 | 5.49 | 0 |  (0 transits with data) |
| 16.06842 d | 118.8 | 1.81 | 5.477 | 78 | candidate |
| 30.26447 d | 155 | 1.82 | 5.315 | 44 | candidate |
| 6.608828 d | 94.6 | 1.1 | 5.291 | 48 | candidate |
| 4.945599 d | 83.64 | 0.994 | 5.282 | 5 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

