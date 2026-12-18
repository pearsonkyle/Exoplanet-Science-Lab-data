# Kepler-1283

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 184008951 | 2 | 2 min | 36,548 | 2460507 to 2460559 |
| Kepler | kplr005546691 | 14 | 29 min | 51,814 | 2454965 to 2456424 |

## Kepler-1283 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.81) | — | — | — | — | — | — | — | not run |
| Kepler | 81 | folded (SNR 9.05) | — | 0.01060 +0.00057 −0.00063 | 87.80 +1.30 −1.23 | 0.387 +0.167 −0.220 | 10.01 +0.73 −0.77 | 9.121 +0.503 −0.432 | 112 +12 −13 | ok, 81 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.81; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 94 transits folded at one period: T0 2455697.39664 ± 0.0107, P 12.9457657 ± 0.00033 d, 98.9 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1283 b folded, Kepler](figures/Kepler-1283_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1283 b subtracted; 36,398 points over 52.6538 d, white noise 46220 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.93513 d | 18550 | 2.54 | 6.127 | 4 | residue (single event: one transit carries 59% of the SNR²) |
| 14.13346 d | 29480 | 1.31 | 6.079 | 3 | candidate |
| 13.65769 d | 22100 | 2.03 | 5.752 | 4 | unstable (single event: one transit carries 71% of the SNR²) |
| 18.42776 d | 31340 | 1.55 | 5.69 | 2 | candidate (single event: one transit carries 74% of the SNR²) |
| 10.10324 d | 18650 | 1.64 | 5.541 | 5 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1283 b subtracted; 51,620 points over 1459.45 d, white noise 374.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.457544 d | 69.91 | 0.671 | 5.243 | 0 |  (0 transits with data) |
| 0.7280809 d | 62.4 | 0.415 | 5.184 | 0 |  (0 transits with data) |
| 7.165508 d | 100.9 | 1.51 | 5.133 | 145 | candidate |
| 0.987245 d | 59.28 | 0.589 | 5.059 | 0 |  (0 transits with data) |
| 11.32545 d | 125 | 1.49 | 5.026 | 94 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

