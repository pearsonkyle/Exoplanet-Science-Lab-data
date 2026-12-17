# Kepler-78

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270701667 | 10 | 2 min, 10 min | 167,159 | 2458683 to 2460559 |
| Kepler | kplr008435766 | 18 | 29 min | 65,262 | 2454954 to 2456424 |

## Kepler-78 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 714 | folded (SNR 14.6) | — | 0.01656 +0.00104 −0.00114 | 75.77 +4.19 −2.33 | 0.641 +0.087 −0.173 | 2.60 +0.09 −0.09 | 0.866 +0.097 −0.073 | 274 +36 −36 | ok, not converged, 353 windows |
| Kepler | 3195 | folded (SNR 153) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit; all 764 transits folded at one period: T0 2459621.24064 ± 0.000742, P 0.3550071 ± 4.86e-7 d, 239 ppm in the fold.

Kepler: too shallow to time transit by transit; all 4030 transits folded at one period: T0 2455688.82535 ± 0.000781, P 0.3550076 ± 6.53e-7 d, 191 ppm in the fold.

TESS fit: 353 of 705 windows fitted (one in 2), to keep the fit under 60000 points.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (180 velocities: HARPN HARPN · DRS 3.3.12, 180; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 32.4 m/s, mass < 0.09475 M Jup (95%), e 0.212 +0.214 −0.155 (consistent with zero: under 0.548 at 95%). The catalogue: K 1.75 m/s, 0.00528587 M Jup, e 0.

![Kepler-78 b folded, TESS](figures/Kepler-78_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-78 b subtracted; 166,575 points over 1875.85 d, white noise 1804 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.72. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 69.92907 d | 953.4 | 3.07 | 7.993 | 4 | candidate |
| 34.96483 d | 627.8 | 3.63 | 7.519 | 7 | alias (odd/even depths differ by 3.1σ; odd/even depths differ by 3.2σ (329 and 865 ppm): an eclipsing binary at 69.9297 d?) |
| 78.72387 d | 1083 | 4.3 | 7.457 | 3 | candidate (single event: one transit carries 67% of the SNR²) |
| 87.68474 d | 849.8 | 3.34 | 7.21 | 4 | candidate (single event: one transit carries 57% of the SNR²) |
| 1.000253 d | 92.57 | 2.81 | 5.864 | 255 | candidate (inconsistent depths: χ²/dof 1.5) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-78 b subtracted; 65,047 points over 1470.42 d, white noise 52.48 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6723955 d | 11.23 | 3.46 | 11.72 | 2003 | residue (inconsistent depths: χ²/dof 2.5; secondary eclipse at phase 0.464, 83% of the transit's depth (SNR 9.7): a companion that bright is a star (eclipsing binary)) |
| 72.65615 d | 79.72 | 6.7 | 10.77 | 18 | residue (single event: one transit carries 76% of the SNR²; inconsistent depths: χ²/dof 33.8; odd/even depths differ by 6.5σ; odd/even depths differ by 6.3σ (36 and 129 ppm): an eclipsing binary at 145.3123 d?) |
| 75.98404 d | 98.7 | 4.53 | 10.73 | 18 | residue (single event: one transit carries 76% of the SNR²; inconsistent depths: χ²/dof 31.1) |
| 37.99009 d | 67.22 | 4.57 | 10.6 | 36 | residue (single event: one transit carries 65% of the SNR²; inconsistent depths: χ²/dof 19.6; odd/even depths differ by 4.3σ; odd/even depths differ by 4.4σ (41 and 97 ppm): an eclipsing binary at 75.9802 d?) |
| 56.94879 d | 78 | 4.85 | 10.5 | 25 | residue (single event: one transit carries 67% of the SNR²; inconsistent depths: χ²/dof 27.4; odd/even depths differ by 7.4σ; odd/even depths differ by 7.3σ (25 and 134 ppm): an eclipsing binary at 113.8976 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

