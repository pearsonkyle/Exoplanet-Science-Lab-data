# Kepler-1457

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164646534 | 7 | 2 min | 120,214 | 2459391 to 2460533 |
| Kepler | kplr006584273 | 13 | 29 min | 50,173 | 2454965 to 2456391 |

## Kepler-1457 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.17) | — | — | — | — | — | — | — | not run |
| Kepler | 20 | folded (SNR 15.8) | — | 0.01450 +0.00051 −0.00053 | 89.41 +0.15 −0.12 | 0.487 +0.079 −0.110 | 47.13 +2.07 −2.15 | 7.415 +0.170 −0.284 | 210 +15 −15 | ok, 20 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.17; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 25 transits folded at one period: T0 2455692.32846 ± 0.00639, P 51.1103068 ± 0.000793 d, 214 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1457 b folded, Kepler](figures/Kepler-1457_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1457 b subtracted; 119,693 points over 1142.48 d, white noise 10750 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 6.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.34146 d | 5437 | 5.33 | 9.964 | 3 | alias (single event: one transit carries 51% of the SNR²; one transit deviates (epoch 4, -4.2σ; another planet's transit or a gap's edge?)) |
| 83.50415 d | 5949 | 4.14 | 9.259 | 3 | alias (single event: one transit carries 67% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (7358 and 3112 ppm): an eclipsing binary at 167.0083 d?) |
| 54.04735 d | 7151 | 3.51 | 9.054 | 3 | unstable (single event: one transit carries 68% of the SNR²) |
| 57.56722 d | 5041 | 3.81 | 8.894 | 4 | alias (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 13.0) |
| 78.48184 d | 6051 | 3.51 | 8.718 | 3 | candidate (single event: one transit carries 70% of the SNR²; odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (7868 and 2630 ppm): an eclipsing binary at 156.9637 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1457 b subtracted; 50,000 points over 1426.41 d, white noise 196.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.17157 d | 122.7 | 0.58 | 6.115 | 0 |  (0 transits with data) |
| 7.88076 d | 123.1 | 0.446 | 6.015 | 0 |  (0 transits with data) |
| 48.30288 d | 225.6 | 0.886 | 5.671 | 0 |  (0 transits with data) |
| 36.10879 d | 112.2 | 1.86 | 5.287 | 29 | candidate |
| 87.53625 d | 136.1 | 2.83 | 5.228 | 13 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

