# Kepler-1581

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121215710 | 9 | 30 min, 2 min | 144,753 | 2458683 to 2460533 |
| Kepler | kplr004548011 | 18 | 29 min | 65,261 | 2454954 to 2456424 |

## Kepler-1581 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 36 | not recovered (fold SNR 2.94) | — | — | — | — | — | — | — | not run |
| Kepler | 209 | folded (SNR 12) | — | 0.00544 +0.00023 −0.00023 | 88.63 +0.85 −0.70 | 0.262 +0.123 −0.160 | 10.93 +0.33 −0.38 | 4.239 +0.120 −0.089 | 30 +3 −2 | ok, 206 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.94; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 232 transits folded at one period: T0 2455688.84597 ± 0.00383, P 6.2838549 ± 0.0000568 d, 26.7 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1581 b folded, Kepler](figures/Kepler-1581_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1581 b subtracted; 144,153 points over 1849.75 d, white noise 3104 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 59.32782 d | 1663 | 6.21 | 8.757 | 3 | candidate (single event: one transit carries 61% of the SNR²) |
| 94.79734 d | 1486 | 6.27 | 7.797 | 2 | alias (single event: one transit carries 75% of the SNR²) |
| 82.00007 d | 1367 | 6.27 | 7.318 | 3 | alias (single event: one transit carries 81% of the SNR²) |
| 85.69696 d | 1124 | 5.78 | 7.19 | 4 | alias (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 8, -3.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.4σ (1922 and 764 ppm): an eclipsing binary at 171.3939 d?) |
| 74.99962 d | 1057 | 6.27 | 6.964 | 3 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 14, -3.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1581 b subtracted; 65,025 points over 1470.42 d, white noise 82.24 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.25. Listed: 9.087404 d (30.05 ppm, SNR 10.38, 149 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.087404 d | 30.05 | 3.53 | 10.38 | 149 | threshold |
| 4.543639 d | 19.52 | 3.29 | 9.095 | 294 | alias (odd/even depths differ by 5.1σ; odd/even depths differ by 5.1σ (9 and 31 ppm): an eclipsing binary at 9.0873 d?) |
| 18.17487 d | 34.91 | 3.2 | 8.151 | 76 | alias |
| 13.95123 d | 23.69 | 5.18 | 7.977 | 96 | threshold |
| 4.327652 d | 14.75 | 4.14 | 7.972 | 313 | threshold (one transit deviates (epoch 96, -5.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

