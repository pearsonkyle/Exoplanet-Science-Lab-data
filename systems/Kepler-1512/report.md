# Kepler-1512

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158989438 | 9 | 30 min, 2 min | 127,734 | 2458683 to 2460533 |
| Kepler | kplr008424002 | 18 | 29 min | 65,262 | 2454954 to 2456424 |

## Kepler-1512 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 3.28) | — | — | — | — | — | — | — | not run |
| Kepler | 65 | folded (SNR 18.8) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.28; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 72 transits folded at one period: T0 2455679.88596 ± 0.0015, P 20.3596020 ± 0.000072 d, 266 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1512 b subtracted; 127,216 points over 1849.77 d, white noise 4005 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.66. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 50.32752 d | 2227 | 2.37 | 7.348 | 4 | candidate |
| 86.14901 d | 4031 | 1 | 6.973 | 2 | candidate |
| 88.18626 d | 3211 | 2.58 | 6.824 | 2 | candidate (single event: one transit carries 63% of the SNR²) |
| 73.48552 d | 2482 | 2.37 | 6.772 | 3 | candidate (single event: one transit carries 54% of the SNR²) |
| 68.23789 d | 2081 | 2.19 | 6.548 | 4 | candidate (single event: one transit carries 52% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1512 b subtracted; 64,811 points over 1470.42 d, white noise 125.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.78. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.10522 d | 258.4 | 3.98 | 11.97 | 14 | residue (single event: one transit carries 64% of the SNR²; inconsistent depths: χ²/dof 25.3; odd/even depths differ by 3.1σ; odd/even depths differ by 3.0σ (193 and 324 ppm): an eclipsing binary at 190.2104 d?) |
| 89.61565 d | 199.1 | 4.76 | 10.15 | 16 | threshold (inconsistent depths: χ²/dof 15.2; odd/even depths differ by 6.5σ; odd/even depths differ by 6.1σ (66 and 310 ppm): an eclipsing binary at 179.2313 d?) |
| 89.1473 d | 200.2 | 5.16 | 9.975 | 14 | residue (single event: one transit carries 64% of the SNR²; inconsistent depths: χ²/dof 29.5; odd/even depths differ by 3.8σ; odd/even depths differ by 3.9σ (121 and 277 ppm): an eclipsing binary at 178.2946 d?) |
| 85.13584 d | 159.1 | 8.45 | 9.47 | 16 | threshold (inconsistent depths: χ²/dof 19.5; odd/even depths differ by 6.5σ; odd/even depths differ by 6.6σ (286 and 63 ppm): an eclipsing binary at 170.2717 d?) |
| 77.59896 d | 214.3 | 2.48 | 9.466 | 19 | candidate (inconsistent depths: χ²/dof 14.2; secondary eclipse at phase 0.806, 83% of the transit's depth (SNR 7.5): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

