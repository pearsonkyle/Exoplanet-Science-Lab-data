# Kepler-1838

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 171585303 | 8 | 30 min, 2 min, 10 min | 83,480 | 2458683 to 2460559 |
| Kepler | kplr005042210 | 28 | 29 min, 59 s | 680,832 | 2454954 to 2456424 |

## Kepler-1838 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 3.1) | — | — | — | — | — | — | — | not run |
| Kepler | 103 | folded (SNR 19.8) | — | 0.00782 +0.00031 −0.00031 | 88.35 +0.76 −0.63 | 0.396 +0.125 −0.169 | 13.85 +0.66 −0.84 | 6.193 +0.209 −0.162 | 61 +5 −5 | ok, 51 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.1; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 113 transits folded at one period: T0 2455693.36635 ± 0.00556, P 12.1468382 ± 0.000159 d, 58.6 ppm in the fold.

Kepler fit: 51 of 102 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1838 b folded, Kepler](figures/Kepler-1838_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1838 b subtracted; 83,106 points over 1875.84 d, white noise 2214 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 10.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.64819 d | 8945 | 13.7 | 17.62 | 2 | alias (single event: one transit carries 100% of the SNR²; odd/even depths differ by 12.2σ (2183 and 9006 ppm): an eclipsing binary at 189.2964 d?) |
| 89.22175 d | 9455 | 3.54 | 16.48 | 2 | candidate (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 0, 15.7σ; another planet's transit or a gap's edge?)) |
| 77.6457 d | 8471 | 3.51 | 15.69 | 2 | candidate (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 0, 16.6σ; another planet's transit or a gap's edge?)) |
| 63.94352 d | 8471 | 3.51 | 15.69 | 2 | candidate (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 0, 16.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 18.9σ; odd/even depths differ by 19.6σ (2855 and 28643 ppm): an eclipsing binary at 127.8870 d?) |
| 98.8218 d | 8471 | 3.51 | 15.69 | 2 | candidate (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 0, 16.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 18.9σ; odd/even depths differ by 19.6σ (2855 and 28641 ppm): an eclipsing binary at 197.6436 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1838 b subtracted; 677,850 points over 1470.43 d, white noise 82.79 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.82259 d | 202.4 | 0.93 | 11.5 | 5 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 20, 30.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.2σ; odd/even depths differ by 3.3σ (148 and 264 ppm): an eclipsing binary at 145.6452 d?) |
| 36.41129 d | 105.3 | 1.14 | 9.416 | 21 | residue (single event: one transit carries 83% of the SNR²; inconsistent depths: χ²/dof 46.9; odd/even depths differ by 8.1σ; odd/even depths differ by 6.1σ (43 and 178 ppm): an eclipsing binary at 72.8226 d?) |
| 13.99546 d | 45.4 | 1.42 | 7.538 | 88 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 105, 27.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.2σ (67 and 29 ppm): an eclipsing binary at 27.9909 d?) |
| 61.5731 d | 40.37 | 8.46 | 7.426 | 21 | threshold |
| 28.68636 d | 43.64 | 2.8 | 6.768 | 45 | alias (single event: one transit carries 67% of the SNR²; inconsistent depths: χ²/dof 10.8) |

![Periodogram, Kepler](figures/residual_kepler.svg)

