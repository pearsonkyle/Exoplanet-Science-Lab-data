# Kepler-1285

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123410927 | 8 | 30 min, 2 min | 101,894 | 2458683 to 2460506 |
| Kepler | kplr008212002 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1285 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 1.9) | — | — | — | — | — | — | — | not run |
| Kepler | 90 | folded (SNR 14.5) | — | 0.00659 +0.00027 −0.00028 | 88.54 +0.48 −0.33 | 0.467 +0.091 −0.150 | 18.32 +0.68 −0.65 | 5.506 +0.279 −0.268 | 43 +4 −4 | ok, 90 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.9; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 98 transits folded at one period: T0 2455700.78254 ± 0.00477, P 14.7966322 ± 0.000167 d, 41.4 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (37 velocities: Gaia RVS, 37): the sets are too coarse for this planet: K < 893.5 m/s, mass < 12.39 M Jup (95%), e held.

![Kepler-1285 b folded, Kepler](figures/Kepler-1285_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1285 b subtracted; 101,445 points over 1822.93 d, white noise 2413 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.65388 d | 1434 | 2.74 | 7.507 | 3 | alias (single event: one transit carries 61% of the SNR²) |
| 72.61878 d | 1423 | 3.54 | 7.108 | 2 | candidate (single event: one transit carries 77% of the SNR²) |
| 79.22049 d | 1423 | 3.53 | 7.106 | 2 | candidate (single event: one transit carries 77% of the SNR²) |
| 96.82504 d | 1419 | 3.53 | 7.098 | 2 | candidate (single event: one transit carries 77% of the SNR²) |
| 49.93388 d | 1233 | 2.32 | 6.912 | 4 | alias (single event: one transit carries 66% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1285 b subtracted; 64,578 points over 1459.45 d, white noise 64.03 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.553987 d | 21.68 | 5.48 | 9.376 | 140 | threshold |
| 19.10768 d | 25.67 | 5.4 | 7.824 | 71 | alias |
| 57.32454 d | 32.68 | 7.87 | 7.297 | 26 | threshold |
| 5.734854 d | 20.5 | 1.96 | 7.075 | 233 | candidate |
| 4.776977 d | 11.72 | 5.35 | 7.025 | 276 | alias (inconsistent depths: χ²/dof 1.4; odd/even depths differ by 6.3σ; odd/even depths differ by 5.8σ (3 and 22 ppm): an eclipsing binary at 9.5540 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

