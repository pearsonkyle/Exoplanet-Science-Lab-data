# Kepler-1466

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159178000 | 9 | 30 min, 10 min, 3 min | 51,298 | 2458683 to 2460533 |
| Kepler | kplr008554701 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1466 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.91) | — | — | — | — | — | — | — | not run |
| Kepler | 43 | folded (SNR 13.9) | — | 0.01363 +0.00049 −0.00050 | 89.07 +0.08 −0.08 | 0.715 +0.036 −0.041 | 44.14 +1.74 −1.82 | 3.875 +0.141 −0.122 | 186 +14 −13 | ok, 42 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.91; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 46 transits folded at one period: T0 2455709.12042 ± 0.00336, P 31.1750956 ± 0.000249 d, 153 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1466 b folded, Kepler](figures/Kepler-1466_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1466 b subtracted; 51,064 points over 1849.77 d, white noise 6289 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 65.89973 d | 28050 | 4.93 | 21.17 | 2 | alias (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 0, -3.1σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.015, 51% of the transit's depth (SNR 10.9): a companion that bright is a star (eclipsing binary)) |
| 97.49788 d | 32510 | 4.18 | 20.82 | 2 | candidate (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 0, -3.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.9σ; odd/even depths differ by 4.9σ (39620 and 24335 ppm): an eclipsing binary at 194.9958 d?) |
| 0.4997686 d | 1165 | 4.13 | 16 | 472 | threshold (inconsistent depths: χ²/dof 7.5; odd/even transits offset by -60.3 min (6.4σ): an eccentric eclipsing binary at 0.9995 d?) |
| 0.5166279 d | 1103 | 4.57 | 15.88 | 456 | candidate (inconsistent depths: χ²/dof 9.8) |
| 1.002274 d | 1602 | 3.98 | 15.18 | 233 | candidate (inconsistent depths: χ²/dof 11.2; secondary eclipse at phase 0.524, 50% of the transit's depth (SNR 7.6): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1466 b subtracted; 64,554 points over 1459.45 d, white noise 176.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.87367 d | 83.74 | 1.11 | 5.95 | 20 | candidate |
| 18.37217 d | 68.94 | 1.76 | 5.573 | 73 | candidate |
| 4.758889 d | 41.19 | 1.22 | 5.398 | 137 | alias |
| 1.599813 d | 29.59 | 0.783 | 5.365 | 0 |  (0 transits with data) |
| 12.5494 d | 42.71 | 2.86 | 5.307 | 107 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

