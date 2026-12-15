# Kepler-1546

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 169466684 | 5 | 2 min | 91,647 | 2459420 to 2460559 |
| Kepler | kplr006226908 | 7 | 29 min | 21,952 | 2454965 to 2456424 |

## Kepler-1546 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.49) | — | — | — | — | — | — | — | not run |
| Kepler | 22 | folded (SNR 20.3) | — | 0.02726 +0.00084 −0.00086 | 89.58 +0.26 −0.26 | 0.266 +0.147 −0.165 | 36.35 +1.24 −1.81 | 4.064 +0.094 −0.074 | 743 +47 −46 | ok, 22 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.49; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 29 transits folded at one period: T0 2455693.36575 ± 0.00353, P 19.5973196 ± 0.000164 d, 764 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1546 b folded, Kepler](figures/Kepler-1546_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1546 b subtracted; 91,343 points over 1139.21 d, white noise 42630 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 5.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.0221 d | 13070 | 2.29 | 5.536 | 6 | residue (single event: one transit carries 53% of the SNR²) |
| 17.58556 d | 16400 | 1.27 | 5.525 | 7 | unstable |
| 8.013596 d | 11400 | 1.13 | 5.5 | 16 | candidate |
| 10.45615 d | 13980 | 1.02 | 5.404 | 12 | candidate |
| 12.02078 d | 8949 | 2.34 | 5.347 | 12 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1546 b subtracted; 21,866 points over 1459.45 d, white noise 438.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 78.37279 d | 812.3 | 1.84 | 7.42 | 6 | residue |
| 98.54365 d | 503 | 3.41 | 6.505 | 6 | candidate (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 11, 4.3σ; another planet's transit or a gap's edge?)) |
| 43.82689 d | 343.5 | 4.04 | 5.984 | 10 | candidate (single event: one transit carries 51% of the SNR²) |
| 63.35408 d | 633.7 | 1.86 | 5.911 | 6 | candidate (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 17, 3.8σ; another planet's transit or a gap's edge?)) |
| 64.33757 d | 512.8 | 2.49 | 5.788 | 7 | candidate (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 17, 4.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (851 and 291 ppm): an eclipsing binary at 128.6751 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

