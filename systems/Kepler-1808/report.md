# Kepler-1808

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121215333 | 2 | 2 min | 34,526 | 2460480 to 2460533 |
| Kepler | kplr004248120 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1808 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 1.84) | — | — | — | — | — | — | — | not run |
| Kepler | 56 | folded (SNR 17.1) | — | 0.03613 +0.01499 −0.00585 | 88.30 +0.11 −0.12 | 0.971 +0.025 −0.017 | 32.77 +1.92 −1.87 | 1.969 +0.160 −0.149 | 1306 +1308 −389 | ok, 15 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.84; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 63 transits folded at one period: T0 2455692.76012 ± 0.00174, P 23.3404131 ± 0.0000966 d, 535 ppm in the fold.

Kepler fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1808 b folded, Kepler](figures/Kepler-1808_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1808 b subtracted; 34,318 points over 53.2488 d, white noise 34040 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5012738 d | 6607 | 0.373 | 5.693 | 95 | candidate |
| 1.881823 d | 8092 | 0.905 | 5.569 | 25 | candidate |
| 14.78318 d | 11930 | 2.42 | 5.431 | 4 | candidate (single event: one transit carries 57% of the SNR²) |
| 5.64466 d | 13520 | 0.854 | 5.398 | 9 | candidate |
| 18.22188 d | 13850 | 2.32 | 5.378 | 3 | candidate (single event: one transit carries 54% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1808 b subtracted; 64,578 points over 1459.45 d, white noise 419.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.378479 d | 100.2 | 1.55 | 5.899 | 241 | candidate |
| 18.77472 d | 227.7 | 1.01 | 5.696 | 5 | candidate |
| 2.274371 d | 88.19 | 0.774 | 5.658 | 0 |  (0 transits with data) |
| 0.7492912 d | 75.75 | 0.293 | 5.238 | 0 |  (0 transits with data) |
| 3.447358 d | 89.28 | 0.968 | 5.211 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

