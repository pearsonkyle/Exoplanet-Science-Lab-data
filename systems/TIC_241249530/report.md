# TIC 241249530

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 241249530 | 3 | 30 min, 2 min, 3 min | 23,607 | 2458843 to 2460313 |

## TIC 241249530 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | 1 | 2.21 | 0.08613 +0.00281 −0.00262 | 86.37 +0.52 −0.25 | 0.456 +0.031 −0.060 | 103.50 +3.25 −2.75 | 2.510 +0.084 −0.080 | 7418 +492 −445 | ok, 1 window |

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (25 velocities: Gaia RVS, 25): the amplitude is not measured: K < 2642 m/s, mass < 24.55 M Jup (95%), e 0.945 +0.012 −0.022, ω 100.4 +30.2 −26.0°. The catalogue: K 463.3 m/s, 4.98 M Jup, e 0.9412.

![TIC 241249530 b folded, TESS](figures/TIC_241249530_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 241249530 b subtracted; 23,377 points over 1469.82 d, white noise 1777 ppm; periods 0.5 to 42.047 d; the periodogram's noise floor is SNR 11.1. Listed: 12.96513 d (5503 ppm, SNR 26.81, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 40.95011 d | 5553 | 3.22 | 27.81 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 35, 19.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 26.3σ; odd/even depths differ by 26.6σ (11249 and 741 ppm): an eclipsing binary at 81.9002 d?) |
| 38.73659 d | 5553 | 3.22 | 27.81 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 37, 19.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 26.3σ; odd/even depths differ by 26.6σ (11249 and 741 ppm): an eclipsing binary at 77.4732 d?) |
| 36.7501 d | 5553 | 3.22 | 27.81 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 39, 19.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 26.3σ; odd/even depths differ by 26.6σ (11249 and 741 ppm): an eclipsing binary at 73.5002 d?) |
| 34.95741 d | 5553 | 3.22 | 27.81 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 41, 19.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 26.3σ; odd/even depths differ by 26.6σ (11249 and 741 ppm): an eclipsing binary at 69.9148 d?) |
| 33.33149 d | 5553 | 3.22 | 27.81 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 43, 19.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 26.3σ; odd/even depths differ by 26.6σ (11249 and 741 ppm): an eclipsing binary at 66.6630 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

