# Kepler-1629

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 351766445 | 8 | 30 min, 10 min, 2 min | 47,473 | 2458683 to 2460506 |
| Kepler | kplr007935997 | 18 | 29 min | 65,262 | 2454954 to 2456424 |

## Kepler-1629 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 49 | not recovered (fold SNR 3.13) | — | — | — | — | — | — | — | not run |
| Kepler | 349 | folded (SNR 9.87) | — | 0.00702 +0.00098 −0.00091 | 86.85 +1.58 −0.80 | 0.662 +0.152 −0.343 | 11.93 +0.43 −0.41 | 1.891 +0.443 −0.414 | 49 +15 −12 | ok, 180 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.13; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 375 transits folded at one period: T0 2455688.76987 ± 0.00193, P 3.8759384 ± 0.0000176 d, 53.4 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1629 b folded, Kepler](figures/Kepler-1629_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1629 b subtracted; 47,163 points over 1822.91 d, white noise 2273 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.10242 d | 2054 | 2.72 | 7.574 | 4 | candidate |
| 99.62772 d | 2945 | 2.51 | 7.484 | 2 | candidate (single event: one transit carries 53% of the SNR²) |
| 68.49406 d | 2349 | 2.95 | 7.478 | 3 | candidate |
| 78.0945 d | 1985 | 2.49 | 7.134 | 4 | candidate (odd/even depths differ by 3.1σ (2868 and 1164 ppm): an eclipsing binary at 156.1890 d?) |
| 73.92925 d | 1939 | 2.72 | 7.07 | 4 | candidate (single event: one transit carries 50% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1629 b subtracted; 64,962 points over 1470.42 d, white noise 116.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.752954 d | 79.89 | 7.97 | 14.08 | 178 | residue (inconsistent depths: χ²/dof 7.2) |
| 15.50692 d | 85.54 | 8.93 | 11.4 | 90 | residue (inconsistent depths: χ²/dof 5.1; secondary eclipse at phase 0.500, 74% of the transit's depth (SNR 8.2): a companion that bright is a star (eclipsing binary)) |
| 81.39423 d | 202 | 6.82 | 11.18 | 19 | threshold (inconsistent depths: χ²/dof 9.1; odd/even depths differ by 5.8σ; odd/even depths differ by 5.7σ (95 and 302 ppm): an eclipsing binary at 162.7885 d?; secondary eclipse at phase 0.095, 77% of the transit's depth (SNR 8.2): a companion that bright is a star (eclipsing binary)) |
| 54.28306 d | 154.3 | 8.87 | 10.71 | 24 | threshold (inconsistent depths: χ²/dof 9.6; odd/even transits offset by -149.7 min (3.0σ): an eccentric eclipsing binary at 108.5661 d?) |
| 23.25553 d | 96.85 | 7.94 | 10.08 | 61 | alias (inconsistent depths: χ²/dof 8.7; secondary eclipse at phase 0.667, 78% of the transit's depth (SNR 7.6): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

