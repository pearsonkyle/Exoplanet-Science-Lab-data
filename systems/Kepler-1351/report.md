# Kepler-1351

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270609625 | 10 | 30 min, 10 min, 2 min | 90,513 | 2458683 to 2460559 |
| Kepler | kplr006697756 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1351 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 280 | not recovered (fold SNR 3.39) | — | — | — | — | — | — | — | not run |
| Kepler | 1448 | folded (SNR 20.9) | — | 0.00885 +0.00028 −0.00025 | 88.32 +1.18 −1.47 | 0.179 +0.152 −0.124 | 6.09 +0.19 −0.18 | 1.136 +0.035 −0.040 | 78 +5 −4 | ok, 1435 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.39; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1560 transits folded at one period: T0 2455694.27121 ± 0.000995, P 0.9161451 ± 0.00000216 d, 77.7 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (25 velocities: Gaia RVS, 25): the sets are too coarse for this planet: K < 6042 m/s, mass < 23.36 M Jup (95%), e held.

![Kepler-1351 b folded, Kepler](figures/Kepler-1351_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1351 b subtracted; 90,063 points over 1875.84 d, white noise 6077 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.23. Listed: 92.912 d (16320 ppm, SNR 13.5, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.3287 d | 16320 | 4.35 | 13.5 | 2 | alias (single event: one transit carries 65% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (14724 and 24890 ppm): an eclipsing binary at 148.6574 d?) |
| 92.912 d | 16320 | 4.35 | 13.5 | 2 | threshold (single event: one transit carries 65% of the SNR²) |
| 51.55447 d | 29360 | 1.13 | 11.49 | 1 |  (1 transit with data) |
| 62.10619 d | 13520 | 3.99 | 10.94 | 3 | alias (single event: one transit carries 73% of the SNR²) |
| 80.46387 d | 11770 | 4.31 | 10.62 | 3 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 0, -3.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.9σ (453 and 11800 ppm): an eclipsing binary at 160.9277 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1351 b subtracted; 64,565 points over 1459.45 d, white noise 187.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.44601 d | 66.75 | 3.28 | 6.953 | 79 | candidate (one transit deviates (epoch 30, -3.8σ; another planet's transit or a gap's edge?)) |
| 87.23112 d | 193.7 | 1.79 | 6.805 | 16 | candidate |
| 1.788855 d | 36.18 | 0.769 | 5.635 | 0 |  (0 transits with data) |
| 1.415823 d | 43.37 | 0.385 | 5.358 | 0 |  (0 transits with data) |
| 0.85037 d | 26.49 | 0.561 | 5.109 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)
