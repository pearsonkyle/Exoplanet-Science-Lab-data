# Kepler-789

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 184300256 | 4 | 2 min | 72,768 | 2460313 to 2460559 |
| Kepler | kplr003869014 | 14 | 29 min | 51,817 | 2454965 to 2456424 |

## Kepler-789 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 4.37) | — | — | — | — | — | — | — | not run |
| Kepler | 124 | folded (SNR 27.6) | — | 0.01729 +0.00039 −0.00038 | 86.98 +0.59 −0.48 | 0.552 +0.057 −0.084 | 10.48 +0.58 −0.51 | 5.400 +0.076 −0.064 | 299 +14 −13 | ok, 121 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.37; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 136 transits folded at one period: T0 2455698.57986 ± 0.00471, P 8.6384666 ± 0.0000966 d, 268 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-789 b folded, Kepler](figures/Kepler-789_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-789 b subtracted; 72,439 points over 246.345 d, white noise 26230 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.62. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.9236 d | 7857 | 5.39 | 6.218 | 3 | candidate (single event: one transit carries 62% of the SNR²) |
| 11.5519 d | 5247 | 3.86 | 5.999 | 9 | candidate |
| 7.214488 d | 7039 | 1.75 | 5.73 | 12 | candidate |
| 22.46034 d | 6309 | 4.49 | 5.518 | 5 | alias (single event: one transit carries 65% of the SNR²) |
| 8.75106 d | 5269 | 2.99 | 5.471 | 11 | residue |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-789 b subtracted; 51,632 points over 1459.45 d, white noise 310.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.341671 d | 86.83 | 1 | 5.523 | 14 | alias |
| 7.469888 d | 113.8 | 0.98 | 5.467 | 0 |  (0 transits with data) |
| 0.5706584 d | 83.94 | 0.135 | 5.41 | 0 |  (0 transits with data) |
| 8.12004 d | 110.2 | 1.1 | 5.37 | 26 | unstable |
| 6.342606 d | 88 | 1.35 | 5.348 | 122 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

